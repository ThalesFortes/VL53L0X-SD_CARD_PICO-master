# 📟 Monitor Ambiente — Sistema Embarcado com Data Logging (Raspberry Pi Pico W)

> Firmware em **C bare-metal** que integra **três sensores I²C**, **registro em cartão SD** (SPI + FatFs), **interface em display OLED** e **navegação por botões físicos** — tudo em um único laço de tempo real, com drivers modulares escritos do zero.

<p>
  <img src="https://img.shields.io/badge/C-99.8%25-blue" alt="C">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-Pico%20W-c51a4a" alt="Pico W">
  <img src="https://img.shields.io/badge/Pico%20SDK-1.5.1-green" alt="SDK">
  <img src="https://img.shields.io/badge/bus-I%C2%B2C%20%2B%20SPI-orange" alt="I2C + SPI">
  <img src="https://img.shields.io/badge/filesystem-FatFs-lightgrey" alt="FatFs">
</p>

---

## 🎯 Visão Geral

Sistema embarcado de monitoramento ambiental construído sobre o **Raspberry Pi Pico W (RP2040)**. Ele mede **distância**, **temperatura** e **umidade**, classifica a proximidade de um objeto em tempo real, sinaliza o estado por **LED RGB**, mostra tudo em um **OLED** e **persiste cada leitura em um cartão microSD** com carimbo de tempo. Um botão físico permite **revisar o histórico gravado** diretamente na tela, com rolagem.

O projeto foi desenvolvido como estudo aprofundado de **integração de periféricos** em sistemas embarcados: dois barramentos distintos (I²C e SPI) operando juntos, um sistema de arquivos real sobre cartão SD e uma interface homem-máquina responsiva — sem sistema operacional, apenas C e o SDK oficial.

---

## ✨ Destaques Técnicos

| Competência | Como aparece no projeto |
| ----------- | ----------------------- |
| **Integração multissensor I²C** | VL53L0X, AHT10 e OLED SSD1306 convivendo no mesmo barramento `i2c0` a 400 kHz |
| **Persistência de dados (SPI + FatFs)** | Gravação append em `dados.txt` num cartão microSD via SPI, com timestamp |
| **Drivers próprios** | Bibliotecas em C escritas do zero para o VL53L0X, o AHT10 e os LEDs |
| **Processamento de sinal** | Filtro de **média móvel** (janela de 5 amostras) para estabilizar a distância |
| **Máquina de estados** | Classificação de proximidade em `ALERTA / MEDIO / LONGE / FORA` com feedback visual |
| **Interface homem-máquina** | OLED em tempo real + navegação de histórico por botão, com rolagem e botão de parada |
| **Robustez** | Tratamento de falha de sensor, timeout de leitura e rejeição de ruído |
| **Firmware bare-metal** | Sem RTOS: controle direto de GPIO, I²C, SPI e temporização |

---

## 🧩 Arquitetura

```
                ┌───────────────────────────────────────────────┐
                │              Raspberry Pi Pico W               │
                │                                                │
   I²C (400kHz) │   ┌──────────┐  ┌────────┐  ┌──────────────┐   │
  ┌─────────────┼──►│ VL53L0X  │  │ AHT10  │  │ OLED SSD1306 │   │
  │ distância   │   │  (ToF)   │  │ T / UR │  │   128×64     │   │
  │             │   └──────────┘  └────────┘  └──────────────┘   │
  │             │        │            │              ▲           │
  │             │        ▼            ▼              │           │
  │             │   ┌────────────────────────────────────────┐  │
  │             │   │  Laço principal (dist_card.c)          │  │
  │             │   │  filtro • estado • UI • log            │  │
  │             │   └────────────────────────────────────────┘  │
  │             │        │                     │                 │
  │        SPI  │        ▼                     ▼                 │
  │  ┌──────────┼──► cartão microSD        LED RGB + botões      │
  │  │ FatFs    │    (dados.txt)           (estado / histórico)  │
  └──┴──────────┴────────────────────────────────────────────────┘
```

---

## 🛠️ Hardware

| Componente | Interface | Função |
| ---------- | --------- | ------ |
| **Raspberry Pi Pico W (RP2040)** | — | Microcontrolador principal |
| **VL53L0X** | I²C | Sensor de distância *Time-of-Flight* |
| **AHT10** | I²C (`0x38`) | Temperatura (°C) e umidade relativa (%) |
| **OLED SSD1306** | I²C | Display 128×64 |
| **Cartão microSD + módulo** | SPI | Armazenamento persistente das leituras |
| **LED RGB** | GPIO | Sinalização do estado de proximidade |
| **2 botões** | GPIO | Abrir histórico / parar histórico |

### Pinout

| Sinal | GPIO | Barramento |
| ----- | ---- | ---------- |
| I²C SDA | GP0 | `i2c0` (400 kHz) — VL53L0X, AHT10, OLED |
| I²C SCL | GP1 | `i2c0` |
| SD MISO | GP16 | `spi0` (1 MHz) |
| SD CS | GP17 | `spi0` |
| SD SCK | GP18 | `spi0` |
| SD MOSI | GP19 | `spi0` |
| Botão Histórico | GP5 | GPIO (pull-up) |
| Botão Parar | GP6 | GPIO (pull-up) |
| LED Verde | GP11 | GPIO |
| LED Azul | GP12 | GPIO |
| LED Vermelho | GP13 | GPIO |

---

## 💡 Como Funciona

A cada ciclo (~200 ms) o firmware:

1. **Lê a distância** do VL53L0X e aplica um **filtro de média móvel** (5 amostras). Leituras muito curtas (`< 50 mm`) são tratadas como ruído e descartadas.
2. **Lê temperatura e umidade** do AHT10 (com *fallback* seguro caso a medição falhe).
3. **Classifica o estado** de proximidade e aciona o LED correspondente:

   | Distância filtrada | Estado | LED | Mensagem no OLED |
   | ------------------ | ------ | --- | ---------------- |
   | `≤ 100 mm` (10 cm) | **ALERTA** | 🔴 Vermelho | `ALERTA: <=10cm` |
   | `101 – 300 mm` | **MEDIO** | 🟢 Verde | `Objeto medio` |
   | `301 – 2000 mm` | **LONGE** | 🔵 Azul | `Objeto longe` |
   | `> 2000 mm` | **FORA** | ⚫ Apagado | `Fora de alcance` |

4. **Atualiza o OLED** com estado, distância, temperatura e umidade.
5. **Registra a leitura** no cartão SD (`dados.txt`), em modo *append*, com carimbo de tempo desde o boot.

### Formato do log no cartão SD

```
[00:12] Dist: 250 mm | Estado: MEDIO | Temp: 26.5C | Umid: 55.2%
```

> O formatador de distância é adaptativo: valores acima de 1 m são exibidos em metros com duas casas, e leituras fora do alcance do sensor são marcadas como `ERRO`.

### Consulta do histórico

Ao pressionar o **botão de histórico (GP5)**, o firmware lê o `dados.txt` e o exibe no OLED com **rolagem automática** (janela de 6 linhas). O **botão de parada (GP6)** interrompe a rolagem e devolve o controle ao monitoramento.

---

## 📂 Estrutura do Projeto

```
.
├── dist_card.c          # Programa principal: laço, filtro, estados, UI e logging
├── vl53l0x.c / .h       # Driver do sensor de distância ToF (I²C)
├── aht10.c / .h         # Driver de temperatura e umidade (I²C)
├── leds.c / .h          # Controle do LED RGB
├── hw_config.c          # Configuração do cartão SD para a FatFs
├── inc/
│   └── ssd1306.*        # Biblioteca do display OLED (+ fontes e bitmaps)
├── lib/FatFs_SPI/       # Sistema de arquivos FAT sobre SPI (SD)
└── CMakeLists.txt       # Build (Pico SDK)
```

---

## 🚀 Como Compilar e Gravar

Requer o **Raspberry Pi Pico SDK (1.5.1)**. Recomenda-se a extensão **Raspberry Pi Pico** no VS Code.

```bash
# 1. Clonar
git clone https://github.com/ThalesFortes/Alert-and-temp-sensors_program.git
cd Alert-and-temp-sensors_program

# 2. Compilar
mkdir build && cd build
cmake ..
make
```

3. Segure **BOOTSEL**, conecte a Pico W via USB e arraste o **`.uf2`** gerado para o disco removível.
4. Abra o **monitor serial (USB)** para acompanhar os logs de distância, estado, temperatura e umidade em tempo real.

---

## 🧠 O que este projeto demonstra

- Domínio de **C para sistemas embarcados** sem sistema operacional.
- Uso simultâneo de **I²C e SPI** com múltiplos dispositivos.
- Implementação de **drivers de sensores** a partir do datasheet.
- **Persistência de dados** com sistema de arquivos real (FatFs) em cartão SD.
- **Filtragem de sinal** e **máquina de estados** para leituras confiáveis.
- Construção de uma **interface homem-máquina** responsiva com display e botões.
- Organização de código **modular e reutilizável**.

## 📈 Próximos Passos

- Exportar os dados em **CSV** para análise em planilhas.
- **Debounce por interrupção (IRQ)** nos botões, no lugar de *polling*.
- Enviar as leituras à nuvem via **Wi-Fi (MQTT/HTTP)** — a placa Pico W já suporta.
- Gráficos de tendência diretamente no OLED.

---

## 👤 Autor

**Thales Fortes** — projeto desenvolvido para estudo e prática de sistemas embarcados.
[GitHub](https://github.com/ThalesFortes)

> 💬 Feedback e sugestões são muito bem-vindos. Se este projeto te chamou atenção, deixe uma ⭐.
