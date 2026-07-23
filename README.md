# 🦀 Rustator Sense

> Controle de hardware para laptops Acer Predator / Nitro no Linux — reescrito em Rust com arquitetura hexagonal (Ports & Adapters).

**Autor:** Diego Martins  
**Licença:** veja [LICENSE](./LICENSE) — uso pessoal e não-comercial é livre; uso comercial exige royalties.

---

## 📌 Sumário

- [O Problema](#-o-problema)
- [A Solução](#-a-solução)
- [Por que Rust + Tauri?](#-por-que-rust--tauri)
- [Arquitetura: Ports & Adapters](#-arquitetura-ports--adapters)
- [Engenharia Reversa: como funciona](#-engenharia-reversa-como-funciona)
- [Stack Técnica](#-stack-técnica)
- [Roadmap de Desenvolvimento](#-roadmap-de-desenvolvimento)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Licença e Regras Comerciais](#-licença-e-regras-comerciais)
- [Créditos](#-créditos)

---

## 🔴 O Problema

O software **Acer PredatorSense** controla tudo no Windows:

- **Modos térmicos:** silencioso, equilibrado, desempenho e turbo
- **Ventoinhas:** curvas customizadas por temperatura
- **RGB do teclado:** por zona ou per-key
- **Bateria:** limitação de carga para preservar vida útil
- **Detecção de fonte:** ajusta comportamento ao conectar/desconectar AC

No Linux, **nada disso funciona nativamente**. O PredatorSense depende de um driver de kernel proprietário que não existe no Linux, e o módulo `acer-wmi` do kernel implementa apenas uma fração dessas funções.

Projetos como **Linuwu-Sense** e **acer-predator-turbo** fizeram engenharia reversa dos métodos WMI/ACPI e criaram módulos de kernel em C que resolvem parte do problema — mas carecem de uma GUI utilizável, são difíceis de manter entre versões de kernel, e não são multi-modelo.

---

## 🟢 A Solução

**Rustator Sense** é um software de controle de hardware para laptops Acer no Linux, construído em **Rust** com frontend em **React + Tauri**.

A diferença fundamental em relação aos projetos existentes:

1. **Reimplementa em Rust** (userspace) a lógica de engenharia reversa que projetos como Linuwu-Sense fizeram em C (kernel module) — com comunicação via `ec_sys` (ports I/O `0x66`/`0x62`) e/ou sysfs do módulo existente.
2. **Arquitetura hexagonal (Ports & Adapters)**: suporte a cada modelo de laptop é um *adapter* isolado. Adicionar um modelo novo = criar um adapter. As camadas superiores (serviços, UI, daemon) **nunca** precisam ser modificadas.
3. **Resiliente a updates de kernel**: se um módulo de kernel quebra numa atualização, apenas o adapter correspondente precisa ser ajustado — o resto do sistema continua funcionando.
4. **GUI nativa leve** via Tauri (~5MB vs ~150MB do Electron).

---

## 🦀 Por que Rust + Tauri?

| Decisão | Motivo |
|---|---|
| **Rust** (backend) | Segurança de memória ao operar com I/O de baixo nível; zero-cost abstractions; ecossistema maduro para syscalls e system programming |
| **Tauri 2.x** (desktop) | Binário ~5MB, boot instantâneo, baixo consumo de RAM; backend em Rust nativo; integra perfeita com React no frontend |
| **React + TypeScript** (UI) | Base forte do autor; velocidade de desenvolvimento; ecossistema de componentes maduro |
| **Ports & Adapters** (arquitetura) | Desacoplamento total entre lógica de negócio e detalhes de hardware; testabilidade; extensibilidade |

---

## 🏛️ Arquitetura: Ports & Adapters

O projeto segue o padrão **Hexagonal Architecture** (Ports & Adapters), também conhecido como *Clean Architecture* na sua essência. A regra é simples:

> **O domínio (core) não conhece o hardware.** Ele define *ports* (traits em Rust) que dizem *o que* pode ser feito. Cada modelo de laptop implementa um *adapter* que diz *como* fazer.

### Diagrama de Camadas

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTERFACE LAYER                               │
│                                                                  │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐     │
│  │ Tauri    │   │ D-Bus    │   │ CLI      │   │ Tray     │     │
│  │ Commands │   │ Service  │   │ (opc.)   │   │ Icon     │     │
│  │ (IPC)    │   │ (daemon) │   │          │   │          │     │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘     │
│       │               │              │              │            │
│       └───────────────┴──────────────┴──────────────┘            │
│                           │                                      │
│                     Tauri IPC / D-Bus                            │
├──────────────────────────────────────────────────────────────────┤
│                    APPLICATION LAYER                              │
│                                                                  │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ ProfileService  │  │ MonitorService   │  │ RGBService     │  │
│  │ (aplica perfis) │  │ (temperatura,    │  │ (animações,    │  │
│  │                 │  │  fan RPM, etc.)  │  │  cores, zonas) │  │
│  └────────┬────────┘  └────────┬─────────┘  └───────┬────────┘  │
│           └─────────────────────┴────────────────────┘           │
│                                 │                                │
│                        chama via Ports                           │
├──────────────────────────────────────────────────────────────────┤
│                    DOMAIN LAYER (Ports)                           │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  trait LaptopHardwareController                          │   │
│  │  ├── fn get_thermal_profile() -> ThermalProfile          │   │
│  │  ├── fn set_thermal_profile(profile)                     │   │
│  │  ├── fn get_fan_speed(zone) -> FanRpm                    │   │
│  │  ├── fn set_fan_curve(zone, curve)                       │   │
│  │  ├── fn get_keyboard_rgb(zone) -> RGBColor               │   │
│  │  ├── fn set_keyboard_rgb(zone, color)                    │   │
│  │  ├── fn get_battery_status() -> BatteryState             │   │
│  │  ├── fn set_charge_limit(percent)                        │   │
│  │  └── fn get_power_source() -> PowerSource                │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Modelos de domínio:                                             │
│  ThermalProfile, FanCurve, RGBColor, BatteryState,              │
│  PowerSource, SensorReading, HardwareProfile                     │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│              INFRASTRUCTURE LAYER (Adapters)                     │
│                                                                  │
│  ┌─────────────────────┐  ┌─────────────────────┐               │
│  │ AcerHeliosNeoAdapter│  │  AcerNitro5Adapter  │               │
│  │ (PHN16-72, i9-14gen)│  │   (modelos futuros) │               │
│  │                     │  │                     │               │
│  │ implementa o trait  │  │  implementa o trait │               │
│  │ via ec_sys / sysfs  │  │  via ec_sys / sysfs │               │
│  └─────────────────────┘  └─────────────────────┘               │
│                                                                  │
│  ┌─────────────────────┐  ┌─────────────────────┐               │
│  │ LinuwuBackendAdapter│  │  NovoModeloAdapter  │               │
│  │ (usa módulo kernel  │  │  (qualquer laptop   │               │
│  │  existente via sysfs│  │   futuro)           │               │
│  └─────────────────────┘  └─────────────────────┘               │
│                                                                  │
│  Backend de comunicação:                                         │
│  ├── EcSysBackend    → ports I/O 0x66/0x62 (acesso direto EC)   │
│  ├── SysfsBackend    → leitura/escrita em /sys/                  │
│  └── WmiAcpiBackend  → chamadas ACPI/WMI (futuro)               │
└──────────────────────────────────────────────────────────────────┘
```

### Como a arquitetura protege contra mudanças

| Cenário | O que muda | O que NÃO muda |
|---|---|---|
| Atualização de kernel quebra o módulo Linuwu | Apenas o `LinuwuBackendAdapter` | Domain, Application, UI |
| Novo modelo de laptop Acer | Criar novo adapter | Domain, Application, UI |
| Trocar backend de sysfs para EC direto | Trocar adapter de comunicação | Domain, Application, UI |
| Mudar de Tauri para CLI puro | Apenas a Interface Layer | Domain, Application, Adapters |
| Contribuição da comunidade para Nitro 5 | Novo adapter no diretório `adapters/` | Nenhuma camada superior |

### Regras de acoplamento (invioláveis)

1. **O Domain nunca importa nada de Infrastructure.** Traits são definidos no domínio; adapters os implementam.
2. **Adapters não conhecem a existência uns dos outros.** Cada adapter é autossuficiente.
3. **A Application Layer depende apenas de traits (ports), nunca de implementações concretas.**
4. **Novos modelos = novos adapters.** Proibido usar `match model_name` espalhado pela codebase.
5. **Cada adapter deve ser testável isoladamente** (mock do trait → testar lógica sem hardware).

---

## 🔧 Engenharia Reversa: como funciona

### A fonte do conhecimento

O **Linuwu-Sense** (e seu predecessor, o `acer-predator-turbo` de JafarAkhondali) realizou engenharia reversa do PredatorSense da Acer para descobrir:

1. **Quais métodos WMI/ACPI** o firmware da Acer expõe
2. **Quais argumentos** cada método espera (ex: `SetTurboMode(1)` ativa turbo)
3. **Quais registradores EC** controlam ventoinhas, RGB e bateria
4. **Como o PredatorSense** se comunica com o driver de kernel proprietário

### O processo de port para Rust

O Linuwu-Sense é um **módulo de kernel em C** (~1500 linhas em `linuwu_sense.c`). Ele:

- Substitui o módulo `acer-wmi` nativo do kernel
- Chama métodos ACPI via `wmi_evaluate_method()`
- Expõe controles via sysfs (`/sys/.../predator_sense/`)

**O Rustator Sense portará essa lógica para Rust**, mas no userspace, de duas formas complementares:

#### Estratégia 1: Backend via Linuwu-Sense (short-term)

```
Rustator (Rust userspace)
    │
    ├── Lê/escreve em /sys/.../predator_sense/* (sysfs do Linuwu)
    │
    └── Não precisa de acesso direto ao EC
        porque o Linuwu já faz isso no kernel
```

Vantagem: desenvolvimento imediato; usa o que já funciona.

#### Estratégia 2: Backend EC direto (long-term, independência total)

```
Rustator (Rust userspace, via ec_sys)
    │
    ├── Usa módulo ec_sys do kernel (embutido, não substitui acer-wmi)
    │
    ├── Lê/escreve ports I/O 0x66 (comando) e 0x62 (dados) do EC
    │
    └── Implementa a lógica de engenharia reversa do Linuwu em Rust
        (saber quais registradores controlar para cada função)
```

Vantagem: independência total de módulos de kernel terceiros; sobrevive a qualquer update.

#### Mapeamento de funcionalidades: C → Rust

| Linuwu-Sense (C, kernel) | Equivalente Rustator (Rust, userspace) |
|---|---|
| `wmi_evaluate_method(WMID_GUID3, ...)` | Adapter chama via `/dev/acpi` ou `ioctl(EC_IOC_READ)` |
| `ec_read(0x6C, &val)` | `ec_sys` read do registrador `0x6C` |
| `ec_write(0x6C, val)` | `ec_sys` write no registrador `0x6C` |
| `platform_profile_notify()` | `SensorReading` emitido via canal tokio |
| sysfs attrs em C | Adapter expõe via trait → Application Service → Tauri Command |

### Registros EC conhecidos (documentação incremental)

> ⚠️ Estes valores são específicos por modelo. O adapter do Helios Neo deve validar cada um.

| Registro | Função | Descoberto por |
|---|---|---|
| `0x6C` | Modo de perfil térmico (0=silencioso, 1=equilibrado, ...) | Linuwu-Sense |
| `0x8C` | Velocidade da ventoinha CPU | Linuwu-Sense |
| `0x9x` | Velocidade da ventoinha GPU | Linuwu-Sense |
| (a documentar) | RGB por zona | Em estudo |

*Esta tabela cresce conforme fazemos engenharia reversa do modelo específico.*

---

## 🛠️ Stack Técnica

### Backend (Rust)

```toml
[dependencies]
tauri = "2"
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
tracing = "0.1"
tracing-subscriber = "0.3"
sysinfo = "0.32"
nix = { version = "0.29", features = ["fs"] }
zbus = "5"                    # D-Bus para daemon privilegiado
serde_json = "1"
thiserror = "2"
```

### Frontend (React + TypeScript)

- **React 19** com Vite
- **TypeScript** strict mode
- **Tailwind CSS 4** para styling
- **Recharts** para gráficos de temperatura em tempo real
- **lucide-react** para ícones

### Sistema

- **systemd** service para daemon privilegiado
- **polkit** para autenticação de privilégios
- **DKMS** (opcional, se usar módulo de kernel)

---

## 🗺️ Roadmap de Desenvolvimento

### Fase 0 — Reconhecimento de Hardware *(semana 1-2)*

- [ ] Identificar modelo exato via `dmidecode`
- [ ] Instalar e testar Linuwu-Sense no hardware
- [ ] Mapear todos os sysfs paths disponíveis
- [ ] Documentar quais features funcionam
- [ ] Capturar dump do ACPI (`acpidump > acpi.dat`)
- [ ] Anotar registradores EC conhecidos

### Fase 1 — Scaffold + MVP Read-Only *(semana 3-5)*

- [ ] Inicializar projeto Tauri 2 + React
- [ ] Definir traits (ports) do domínio
- [ ] Implementar primeiro adapter (LinuwuBackendAdapter)
- [ ] Dashboard: temperatura CPU/GPU, fan RPM, modo atual, bateria
- [ ] Tudo read-only, sem necessidade de root

### Fase 2 — Daemon + Controle *(semana 6-9)*

- [ ] Daemon Rust como systemd service
- [ ] Comunicação via D-Bus ou Unix socket
- [ ] Escrita: mudar perfil térmico, ajustar ventoinha
- [ ] Controle RGB do teclado (por zona)
- [ ] Polkit para autenticação
- [ ] Tratamento de erros e status de backend

### Fase 3 — EC Direto *(semana 10-14)*

- [ ] Adapter `EcSysBackend` com acesso direto ao EC
- [ ] Port da lógica de engenharia reversa do Linuwu para Rust
- [ ] Redundância: se LinuwuBackend falhar, tentar EcSysBackend
- [ ] Detecção automática de modelo no boot

### Fase 4 — Polimento *(contínuo)*

- [ ] Perfis salváveis (gaming, dev, bateria, custom)
- [ ] Auto-switch AC/bateria
- [ ] RGB com animações (onda, respiração, etc.)
- [ ] Gráficos de temperatura em tempo real
- [ ] Tray icon com quick-toggle
- [ ] Empacotamento (pacman/AUR, deb, rpm)
- [ ] Suporte multi-modelo (adapters adicionais)

---

## 📁 Estrutura do Projeto

```
rustator-sense/
├── Cargo.toml
├── LICENSE
├── README.md
├── src-tauri/                    # Backend Rust (Tauri)
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs               # Entry point do Tauri
│       ├── lib.rs
│       ├── domain/               # Camada de domínio (PORTS)
│       │   ├── mod.rs
│       │   ├── models.rs         # ThermalProfile, FanCurve, RGBColor...
│       │   └── ports.rs          # trait LaptopHardwareController
│       ├── application/          # Camada de aplicação (SERVICES)
│       │   ├── mod.rs
│       │   ├── profile_service.rs
│       │   ├── monitor_service.rs
│       │   └── rgb_service.rs
│       ├── adapters/             # Camada de infraestrutura (ADAPTERS)
│       │   ├── mod.rs
│       │   ├── linuwu_backend.rs # Backend via módulo Linuwu-Sense
│       │   ├── ecsys_backend.rs  # Backend via EC direto (futuro)
│       │   └── models/           # Um adapter por modelo de laptop
│       │       ├── mod.rs
│       │       └── helios_neo.rs # Acer Predator Helios Neo (i9-14gen)
│       ├── infrastructure/       # Cross-cutting (logging, config, etc.)
│       │   ├── mod.rs
│       │   ├── sysfs.rs          # Utilitários de leitura/escrita sysfs
│       │   ├── ec_io.rs          # Comunicação com EC via ports I/O
│       │   └── config.rs         # Persistência de configurações
│       └── commands/             # Tauri Commands (IPC com frontend)
│           ├── mod.rs
│           ├── thermal.rs
│           ├── fan.rs
│           ├── rgb.rs
│           └── battery.rs
├── src/                          # Frontend React
│   ├── App.tsx
│   ├── components/
│   │   ├── Dashboard.tsx
│   │   ├── ThermalControl.tsx
│   │   ├── FanControl.tsx
│   │   ├── RGBControl.tsx
│   │   └── BatteryControl.tsx
│   ├── hooks/
│   │   └── useHardware.ts
│   └── types/
│       └── hardware.ts
├── daemon/                       # Daemon systemd privilegiado (Rust)
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── systemd/
│   ├── rustator-sense.service
│   └── rustator-sense.dbus.conf
└── docs/
    ├── EC_REGISTERS.md           # Documentação de registradores EC por modelo
    ├── WMI_METHODS.md            # Métodos WMI/ACPI descobertos
    └── ARCHITECTURE.md           # Detalhamento da arquitetura
```

---

## ⚖️ Licença e Regras Comerciais

Este projeto utiliza uma **licença personalizada de código aberto com restrição comercial**.

### Resumo (linguagem simples)

| Quem | Pode? | Condição |
|---|---|---|
| **Pessoas físicas** usando em computador pessoal | ✅ Sim | Gratuitamente, sem restrições |
| **Projetos open-source** não-comerciais | ✅ Sim | Gratuitamente, com atribuição |
| **Contribuidores** (qualquer pessoa) | ✅ Sim | Contribuições aceitas, mas IP permanece do autor |
| **Empresas** usando internamente | ⚠️ Sim | Devem pagar royalties ao autor |
| **Empresas** distribuindo/revendendo | ⚠️ Sim | Devem pagar royalties ao autor |
| **Qualquer um** reivindicando propriedade | ❌ Não | A propriedade intelectual é integralmente de Diego Martins |

### Regras fundamentais

1. **A propriedade intelectual deste software pertence integralmente e exclusivamente a Diego Martins.**
2. **Uso pessoal e não-comercial é livre e gratuito**, incluindo estudo, modificação para uso próprio e distribuição de modificações não-comerciais.
3. **Qualquer uso comercial — direto ou indireto, interno ou externo, por uma empresa ou pessoa jurídica — exige o pagamento de royalties ao autor.** Por "uso comercial" entende-se, sem limitação:
   - Instalação em máquinas de funcionários para fins empresariais
   - Distribuição como parte de um produto ou serviço
   - Uso em infraestrutura de produção comercial
   - Revenda, licenciamento ou sub-licenciamento
4. **Contribuições da comunidade são bem-vindas**, mas ao contribuir, o contribuidor concorda que:
   - A propriedade intelectual da contribuição é transferida para Diego Martins
   - A contribuição passa a ser regida pela mesma licença
   - Nenhuma contribuição concede direitos de propriedade ao contribuidor
5. **O valor dos royalties** deve ser acordado diretamente com o autor antes do uso comercial.

Veja o arquivo [LICENSE](./LICENSE) para os termos completos.

---

## 🙏 Créditos

Este projeto não existiria sem o trabalho pioneiro de engenharia reversa realizado por:

- **0x7375646F** — [Linuwu-Sense](https://github.com/0x7375646F/Linuwu-Sense): módulo de kernel para Predator/Nitro
- **JafarAkhondali** — [acer-predator-turbo-and-rgb-keyboard-linux-module](https://github.com/JafarAkhondali/acer-predator-turbo-and-rgb-keyboard-linux-module): predecessor, fonte primária de descoberta dos métodos WMI
- **Hirschmann** — [nbfc](https://github.com/hirschmann/nbfc): NoteBook FanControl, referência para controle de ventoinhas via EC

A engenharia reversa que estes projetos realizaram é a base de conhecimento técnico sobre a qual o Rustator Sense é construído.

---

## 🚀 Começando

```bash
# Clone o repositório
git clone <repo-url>
cd rustator-sense

# Pré-requisitos: Rust, Node.js/Bun, Tauri CLI
# Instale as dependências do frontend
bun install

# Rode em modo de desenvolvimento
bun tauri dev
```

> ⚠️ **Requisitos de hardware:** Este software foi projetado para laptops Acer Predator Helios Neo (i9-14ª geração, RTX 4070). Outros modelos requerem adapters específicos.

---

**Autor:** Diego Martins  
**Projeto:** Rustator Sense  
**Status:** Em desenvolvimento
