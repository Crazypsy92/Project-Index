# Personal R&D Project Index

A centralized index for my personal development projects, covering source repositories, technical documentation, development progress, testing, and delivery records.

## 1. Overview

This repository is the public navigation page for my personal R&D projects. It lists only projects and information intended for public disclosure. Each independent project can have its own repository, while this index records which public projects are currently registered on GitHub.

Private projects, confidential work, and internal project details should be tracked in a separate private index if needed. Do not list private repository links or sensitive project metadata in this public index.

- **Independent repositories:** Keep each project's source code, dependencies, tests, and documentation organized separately.
- **Centralized navigation:** Find registered projects by category and open their repositories quickly.
- **Progress tracking:** Record project status, milestones, technical decisions, and pending tasks.
- **Testing and verification:** Preserve test results, failure evidence, and acceptance records.
- **Long-term maintenance:** Keep links and statuses accurate; retain a history of repositories that have been removed.

## 2. Current Project Directory

_Last reviewed on 2026-12-30 against all public repositories currently published under GitHub user Crazypsy92._

### 2.1 Robotics and Simulation

| Project | Repository | Description | Status |
| --- | --- | --- | --- |
| Real Robot Control and Grasping | Not registered | Real robot motion control, grasping workflows, and safety verification | Not registered on GitHub |
| ROS 2 Host Station | [ros2-host-station](https://github.com/Crazypsy92/ros2-host-station) | ROS 2 Jazzy host supervisory controller with MuJoCo and STM32/ESP32 bridges; virtual loopback and MuJoCo tests, plus a Windows-WSL2 TCP bridge benchmark | In Progress |
| VLA Validation Records | [vla-validation-records](https://github.com/Crazypsy92/vla-validation-records) | Archive of X-VLA and SmolVLA inference, action physical-semantics audits, and LIBERO/MuJoCo simulation acceptance records; Tasks 010–022-A archived; simulation-only validation, no real robot deployment | Maintenance |
| VLM Workflow Planner | [vl-workflow-planner](https://github.com/Crazypsy92/vl-workflow-planner) | Windows desktop VLM + RAG planner: visual screening, scene-isolated rule retrieval, schema-validated WorkflowPlan JSON, annotated 2D output, and offline RealSense D435i capture | In Progress (initial open-source release) |

### 2.2 Computer Vision and Perception

| Project | Repository | Description | Status |
| --- | --- | --- | --- |
| RGB-D Vision Module | Not registered | RGB-D acquisition, depth processing, segmentation, and geometric computation | Not registered on GitHub |
| Shelf Product Localization | Not registered | Product detection, instance segmentation, OCR, and 3D localization | Not registered on GitHub |

### 2.3 Embedded Systems

| Project | Repository | Description | Status |
| --- | --- | --- | --- |
| STM32F103 FreeRTOS MultiButton | [STM32F103-FreeRTOS-MultiButton](https://github.com/Crazypsy92/STM32F103-FreeRTOS-MultiButton) | FreeRTOS button input demo on STM32F103C8T6 using the MultiButton state machine; KEY1 turns LED on, KEY2 turns LED off | Completed |
| STM32 LL Delay | [STM32_LL_Delay](https://github.com/Crazypsy92/STM32_LL_Delay) | STM32 low-level development and delay-related functionality | Paused; repository retained, no active updates planned |
| STM32F103 GC9A01 + W25QXX SPI Bus | [stm32f103-gc9a01-w25qxx-spi-bus](https://github.com/Crazypsy92/stm32f103-gc9a01-w25qxx-spi-bus) | Bare-metal dual-SPI (SPI1 + SPI2) driver with DMA driving a GC9A01 240×240 TFT and a W25Q128 16 MB NOR flash on STM32F103C8T6; layered bus abstraction with ISR-safe arbitration, per-device clock switching, single-key interactive demo, and host-side CI tests | Maintenance |
| STM32F103 AT24xx I2C Bus | [stm32f103-at24xx-i2c-bus](https://github.com/Crazypsy92/stm32f103-at24xx-i2c-bus) | Bare-metal AT24Cxx I2C EEPROM driver sharing one I2C bus with an SSD1306 OLED on STM32F103C8T6; five-layer architecture (bus arbitration, software/hardware backends, port layer, protocol layer) with ACK-polling write cycles, page-split writes, async transfer interface, and key-driven demo | Under Verification |
| InsightRTOS on STM32F103ZE | [InsightRTOS-STM32F103ZE-ST7789](https://github.com/Crazypsy92/InsightRTOS-STM32F103ZE-ST7789) | Early-alpha integration of a self-developed Cortex-M3 RTOS (v0.7.5 kernel snapshot) on STM32F103ZET6: MCU-agnostic SPI bus with DMA, ST7789 240×240 display driver, 4-page LCD demo, and a dual-task RTOS smoke image built via CMake presets | In Progress (v0.1.0-alpha; known SPI/DMA timeout budget issue being fixed) |
| STM32F103 W25QXX LittleFS | [stm32f103-w25qxx-littlefs](https://github.com/Crazypsy92/stm32f103-w25qxx-littlefs) | Bare-metal LittleFS on STM32F103C8T6 + W25Qxx SPI2 NOR Flash with static buffers (`LFS_NO_MALLOC`), SSD1306 OLED (`free_menu` multi-level UI), and TIM3 4x quadrature EC11 encoder | Completed |
| STM32F103 CANLab | [STM32-CANLab](https://github.com/Crazypsy92/STM32-CANLab) | Bare-metal STM32F103C8T6 CAN bus lab with register-level bxCAN, interrupt/queue-driven TX/RX, CRC-8 heartbeat frames, 32-byte CAN-TP, three-bank filters, high-load stress, bitrate-mismatch recovery, and IWDG recovery; v1.0 baseline sealed with dual-board hardware evidence | Completed |
| STM32F103 ModbusLab | [STM32-ModbusLab](https://github.com/Crazypsy92/STM32-ModbusLab) | Modbus RTU/RS485 slave and master lab on STM32F103C8T6 using a MCU-independent C protocol core; four-slave scheduler, FC08 diagnostics, byte-order handling, safe parameter changes, IWDG recovery, and host plus dual-board RS485 verification; V1.0 sealed | Completed |
| STM32F103 USART Multi-Strategy RX Lab | [STM32-USARTLab](https://github.com/Crazypsy92/STM32-USARTLab) | Bare-metal LL/CMake USART1 lab on STM32F103C8T6: four runtime-switchable RX strategies (Ring / PingPong / SimDouble / RxneIdle), lock-free SPSC ring buffer, interrupt-driven TX, SSD1306 OLED + EC11 monitor, VOFA+ FireWater telemetry, serial command parser, and R0–R7.1 board-level evidence; v1.0 sealed | Completed (physical EC11/OLED manual check pending) |
| STM32F103 ADC1 Multi-Strategy Lab | [STM32-ADCLab](https://github.com/Crazypsy92/STM32-ADCLab) | Converted from STM32-USARTLab to ADC1 eight-strategy acquisition on STM32F103C8T6 (PA0/PA1, 12 MHz ADC clock): Poll / Int / Ring / Double / Single / Inj / Dual / Tim over a shared strategy pool, with OLED + EC11 monitor, VOFA+ FireWater and serial command console; eight-strategy board-level validation recorded, external reference-voltage calibration not performed | Under Verification (board-level passed; calibration pending) |
| STM32F103 ADC DMA Double-Buffer RTOS | [Adc_Dma_Double_Cache_Rtos](https://github.com/Crazypsy92/Adc_Dma_Double_Cache_Rtos) | STM32F103C8T6 ADC1 + DMA1 circular A/B double-buffer (64 samples per channel per half, HT/TC interrupts) with FreeRTOS ADC/UI tasks, EC11 + SSD1306 OLED monitor/waveform/control menus, VOFA+ FireWater telemetry, and a layered CMake build; board test recorded matched A/B block and HT/TC interrupt counters, zero DMA errors, decoded OLED buffers, and USART1 output (SWD-injected input; physical EC11/OLED check pending) | Under Verification (board-level passed; physical EC11/OLED check pending) |
| STM32F103 EC11 Multi-Mode Encoder Lab | [STM32-EC11Lab](https://github.com/Crazypsy92/STM32-EC11Lab) | STM32F103C8T6 bare-metal LL/CMake EC11 lab with four hot-switchable counting strategies (EXTI A-fall with non-blocking debounce, EXTI AB 4× quadrature, TIM3 hardware encoder, TIM2 1 ms polling), SSD1306 OLED diagnostics, KEY/EC11 reset, and CMake presets | In Progress (implementation present; no board-level verification recorded) |
| STM32F103 Internal Flash Lab | [STM32-FlashLab](https://github.com/Crazypsy92/STM32-FlashLab) | STM32F103C8T6 internal Flash (FPEC) LL/CMake lab: unlock/lock, page erase, half-word/word and full-page programming with readback, address guards, and a linker-reserved 1 KiB test page; six-step power-on self-test PASS on board with serial/SWD evidence, SSD1306 OLED step pages, and EC11/KEY re-run navigation (physical EC11/button check and long-term retention tests pending) | Under Verification (board self-test passed; EC11/button manual check and long-term retention pending) |
| STM32F407 SdCard | [STM32F407-SdCard](https://github.com/Crazypsy92/STM32F407-SdCard) | STM32F407ZGT6 SD/FatFs example with compile-time SDIO 4-bit + DMA2 or soft-SPI backend, ST7789 display, KEY1 navigation, 64 KB read/write benchmark, and archived acceptance evidence; V1.0 sealed | Completed |
| STM32 OLED + EC11 Declarative Menu | [stm32-oled-ec11-menu](https://github.com/Crazypsy92/stm32-oled-ec11-menu) | Lightweight declarative multi-display menu framework (`free_menu` + `menu_hal`, four portable files) with SSD1306 differential refresh, TIM3 hardware EC11 decoder, MultiButton support, and a register-level dual-node bxCAN test application | Maintenance |
| BLDC ControlLab | [BLDC-ControlLab](https://github.com/Crazypsy92/BLDC-ControlLab) | STM32F407 BLDC motor control lab intended for PWM modulation, FOC, encoder feedback, and closed-loop motion control; the repository currently contains only the initial display/flash BSP migration, with no README or BLDC/FOC code yet | In Progress (repository seeding only) |
| VirtualEmbeddedLab | [VirtualEmbeddedLab](https://github.com/Crazypsy92/VirtualEmbeddedLab) | Software-only embedded lab on QEMU, Zephyr native_sim, and Renode: Host C11/FatFs, Cortex-M3 FreeRTOS, CAN, Modbus RTU/TCP, I2C, micro-ROS, fault injection, and scripted acceptance gates; some stages remain blocked and real hardware is untested | In Progress |
| Embedded Black Box Recorder | Not registered | Fault logging, data storage, recovery, and reliability testing | Not registered on GitHub |

### 2.4 Personal Development Tools

| Project | Repository | Description | Status |
| --- | --- | --- | --- |
| Research Data Analysis Tool | Not registered | Data processing, statistical analysis, visualization, and export | Not registered on GitHub |
| Personal Study System | Not registered | Question bank management, practice sessions, error tracking, and learning statistics | Not registered on GitHub |
| AI Skill Hub | [skill-hub](https://github.com/Crazypsy92/skill-hub) | Central hub for personal AI Skills; one branch per skill (unified-content-notes, article-refinement, engineering-worklog, daily-review, academic-research-suite). Replaces the former unified-content-notes and engineering-worklog-skill repositories. | Registered |
| Social2MD | [social2md](https://github.com/Crazypsy92/social2md) | Unified social-content archiving pipeline across videos and documents with shared task state, ASR/OCR, Markdown export, quality checks, resume support, and disk protection; Douyin is integrated, the Bilibili adapter awaits real end-to-end acceptance, and Xiaohongshu is not yet integrated | In Progress |

### 2.5 Project Management and Documentation

| Project | Repository | Description | Status |
| --- | --- | --- | --- |
| Personal Record Templates | [personal-project-record-templates](https://github.com/Crazypsy92/personal-project-record-templates) | Four lightweight Obsidian Markdown templates: daily logs, weekly reports, calendar-style monthly reviews, and a consolidated single-file R&D project record | Registered |
| Personal R&D Project Index | [Project-Index](https://github.com/Crazypsy92/Project-Index) | Central navigation and status index for personal projects | Current repository |
| Book Archive | [book-relay](https://github.com/Crazypsy92/book-relay) | Long-term book reading and close-reading archive: Mao Selected Works (157 pieces), Lu Xun, classical works, and Yu Hua reading projects, plus a separate game-lore section; GitHub serves as the archival copy | In Progress |

## 3. Project Status Definitions

| Status | Description |
| --- | --- |
| Planned | Objectives defined; development has not started |
| In Progress | Active development or issue resolution |
| Under Verification | Testing, regression, or real-world validation in progress |
| Maintenance | Core functionality established; ongoing maintenance and improvements |
| Paused | Development is not currently active; existing repository and records are retained |
| Completed | Acceptance criteria for the defined scope have been met |
| Archived | No longer actively developed; historical records are retained |
| Not registered on GitHub | The project may exist locally, but no GitHub repository is registered in this index |

Project status should be based on actual evidence. Completing implementation does not necessarily mean that all tests have passed or that the entire project has been accepted.

## 4. Project Documentation Standards

Each project may maintain documentation according to its needs. The following information is recommended:

1. **Project Overview:** Objectives, technology stack, responsibilities, and current status.
2. **Technical Design:** Architecture, module boundaries, interfaces, and key decisions.
3. **Development Progress:** Completed work, changes, and outstanding issues.
4. **Testing and Verification:** Test environment, scope, passed and failed tests, and blocked items.
5. **Issue Tracking:** Symptoms, root-cause analysis, troubleshooting, and resolution.
6. **Delivery Records:** Versions, important commits, usage instructions, and deliverables.
7. **Next Steps:** Priorities, prerequisites, and acceptance criteria for upcoming work.

For ready-to-use Obsidian Markdown templates, see [Personal Record Templates](https://github.com/Crazypsy92/personal-project-record-templates): daily logs, weekly reports, calendar-style monthly summaries, and a single-file project record. Templates are organized under [`templates/`](https://github.com/Crazypsy92/personal-project-record-templates/tree/main/templates).

## 5. New Project Registration Workflow

When registering a new project:

1. Create an independent GitHub repository if the project needs one.
2. Add a project README describing its purpose, environment, and usage.
3. Add relevant GitHub Topics.
4. Register the project under the appropriate category in this index.
5. Add the repository link, description, and evidence-based status.
6. Update milestones, testing evidence, and next steps as development progresses.

Only the relevant section of this document needs to be updated when a project's repository or status changes.

## 6. Repository Management Guidelines

- Use concise, descriptive repository names.
- Keep each independent project's source code, dependencies, tests, and documentation in its own repository.
- Extract reusable functionality into separate modules when appropriate.
- Use clear Git commit messages and preserve important verification evidence.
- Pause or archive inactive projects when appropriate instead of deleting valuable development history.
- Before deleting a repository, ensure any source code and records that need to be retained have been backed up locally.
- Keep this public index limited to projects and information intended for public disclosure.
- If private projects need an index later, create a separate private index; do not include private repository links or sensitive project metadata here.
- Never commit unauthorized company source code, confidential data, passwords, API keys, access tokens, or other sensitive information to public repositories.

## 7. Maintenance Checklist

- [x] Register the two remaining project repositories in this index.
- [x] Mark the STM32 LL Delay project as paused.
- [x] Register AI Skill Hub (consolidated all AI skills; former unified-content-notes and engineering-worklog-skill repositories retired).
- [x] Register the STM32F103 SPI bus, I2C bus, and RTOS repositories.
- [x] Register the remaining public repositories (STM32-CANLab, STM32-ModbusLab, STM32F407-SdCard, stm32-oled-ec11-menu, BLDC-ControlLab, VirtualEmbeddedLab, ros2-host-station, vla-validation-records, vl-workflow-planner, social2md, book-relay).
- [x] Register the newly published STM32-USARTLab and STM32-ADCLab repositories.
- [x] Register the newly published STM32-FlashLab, STM32-EC11Lab, and Adc_Dma_Double_Cache_Rtos repositories.
- [ ] Register other projects if and when GitHub repositories are created.
- [ ] Review repository links and project statuses periodically.

---

**Management principle:** Each independent project has its own repository when needed. This index provides centralized navigation, project records document development, test evidence supports conclusions, and Git history preserves changes.
