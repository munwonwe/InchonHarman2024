# InchonHarman2024 | 하만 임베디드 교육 실습

2024년 하만 임베디드 교육용 ATmega128 및 STM32F411 실습을 모은 저장소입니다. 예제는 디지털 입출력(GPIO), 외부 인터럽트(EXTI), 타이머, 아날로그-디지털 변환(ADC), 직렬 통신(UART)을 다룹니다.

## MCU와 주변장치 제어

| MCU | 아키텍처 | 코드에서 사용하는 제어 방식 |
| --- | --- | --- |
| ATmega128 | 8비트 AVR | `DDRx`와 `PORTx`로 입출력을, `EIMSK`와 `EICRB`로 외부 인터럽트를 설정합니다. ADC와 UART의 레지스터도 직접 설정합니다. |
| STM32F411 | 32비트 Arm Cortex-M4 | STM32Cube의 하드웨어 추상화 계층(HAL)과 CubeMX 생성 초기화 코드를 사용합니다. `HAL_GPIO_WritePin`, `HAL_TIM_Base_Start_IT` 같은 API로 동작을 요청하고 콜백에서 이벤트를 처리합니다. |

레지스터 직접 제어에서는 데이터시트에 따라 비트와 값을 지정합니다. HAL은 핸들, 초기화 구조체, API로 같은 종류의 설정을 표현하므로 핀 배치, 클록, 인터럽트 설정은 프로젝트의 `.ioc`와 생성 코드에서 함께 확인할 수 있습니다.

## 실습 경로

| MCU | 주제 | 프로젝트 | 소스에서 확인한 내용 |
| --- | --- | --- | --- |
| ATmega128 | GPIO · 외부 인터럽트 | [test01](ATmega128/ATmega/test01/test01) | 포트 입출력과 외부 인터럽트 실습 함수가 있으며 `main`은 `test4()`를 호출합니다. |
| ATmega128 | 외부 인터럽트 | [project02-intr](ATmega128/ATmega/test01/project02-intr) | INT4–INT6, 카운터 상태 전환, 4자리 7세그먼트 표시를 다룹니다. |
| ATmega128 | 타이머 · ADC | [project03](ATmega128/ATmega/test01/project03) | `main-Timer.c`에 주석 처리된 타이머 실습이 남아 있습니다. 현재 진입점 `Newtest1.c`는 ADC 채널 0을 읽어 7세그먼트에 표시합니다. |
| ATmega128 | ADC | [test05_ADC](ATmega128/ATmega/test01/test05_ADC) | ADC 채널 0을 반복해서 읽어 4자리 7세그먼트에 표시합니다. |
| ATmega128 | UART | [test06-UART](ATmega128/ATmega/test01/test06-UART) | UART를 초기화하고 순번을 포함한 문자열을 약 1초 간격으로 전송합니다. |
| STM32F411 | GPIO · EXTI | [Test001-GPIO](STM32F411/Test001-GPIO) | 버튼 입력과 LED 출력, EXTI 콜백에서 버튼 횟수를 보내는 USART2 출력을 다룹니다. |
| STM32F411 | 타이머 | [test002-Timer](STM32F411/test002-Timer) | 버튼으로 시작해 TIM3 인터럽트를 활성화하고, 주기 콜백에서 USART2로 메시지를 보냅니다. |

## 디렉터리 구조

```text
InchonHarman2024/
├── .gitignore
├── README.md
├── ATmega128/
│   ├── .gitignore
│   ├── LICENSE
│   ├── README.md
│   └── ATmega/test01/
│       ├── test01.atsln
│       ├── test01/
│       ├── project02-intr/
│       ├── project03/
│       ├── test05_ADC/
│       └── test06-UART/
└── STM32F411/
    ├── .gitignore
    ├── README.md
    ├── Test001-GPIO/
    └── test002-Timer/
```

Atmel Studio 솔루션은 다섯 프로젝트를 상대 경로로 참조합니다. MCU 이름으로 상위 디렉터리를 나누고 그 아래에 원본 구조를 유지했습니다. 원본에서 이미 추적하던 `Debug/`의 Makefile과 ELF·HEX·MAP 등 산출물, `.vs/` 캐시는 이력 및 파일 비교를 위해 보존했습니다. 루트의 `.gitignore`는 새 로컬 산출물과 캐시가 추가되는 것을 방지합니다.

## 개발 환경과 실행

- **ATmega128** — Windows의 Atmel Studio 7에서 [test01.atsln](ATmega128/ATmega/test01/test01.atsln)을 열고 대상 프로젝트를 빌드합니다. `test05_ADC.cproj`는 AVR용 XC8 2.36을 지정합니다. 원본 `Debug/Makefile`에 Windows 설치 경로가 있으므로 Linux에서는 AVR GNU 도구체인으로 ATmega128을 대상으로 빌드합니다. 보드에서 실행하려면 프로그래머로 새 HEX를 플래시에 기록하고 실습에 맞춰 스위치, 7세그먼트, ADC 입력 또는 UART 터미널을 연결합니다.
- **STM32F411** — STM32CubeIDE에서 각 `.project`를 기존 프로젝트로 가져옵니다. 두 `.ioc`는 NUCLEO-F411RE와 STM32Cube FW_F4 V1.28.0을 지정합니다. 빌드에 필요한 HAL, CMSIS, STM32F411 시작 코드는 일치하는 펌웨어 패키지에서 준비합니다. CubeMX 코드 재생성이 필요하면 별도 복사본에서 실행하고 기존 소스와 비교합니다. 보드에서 실행하려면 ST-LINK로 펌웨어를 올리고 실습에 맞춰 LED, 버튼, USART2를 확인합니다.

## 원본 저장소 및 통합 이력

| 원본 | 가져온 `main` 커밋 | 보존한 커밋 | 추적 파일 |
| --- | --- | ---: | ---: |
| [InchonHarman2024](https://github.com/munwonwe/InchonHarman2024) | `c85cd478099457337487ad8fb70072f9a38bafa5` | 11 | 70 |
| [Harman_STM32](https://github.com/munwonwe/Harman_STM32) | `a3af2fba3891fc004cc38251735a0b2b737e3c06` | 4 | 35 |

기존 `InchonHarman2024` 저장소에 `Harman_STM32` 실습을 통합했습니다. 통합 커밋은 두 저장소의 통합 전 `main`을 부모로 참조합니다. 따라서 기존 커밋 ID, 작성자, 날짜, 부모 관계를 그대로 조회할 수 있습니다. ATmega128 원본의 [GPL v2 라이선스 파일](ATmega128/LICENSE)과 STM32 소스의 저작권 및 라이선스 헤더를 원래 위치에 보존했습니다. STM32 원본에는 별도 `LICENSE` 파일이 없었습니다.

## 검증 결과

- 원본 105개 추적 파일의 상대 경로, 파일 모드, Git blob ID 및 체크아웃 파일의 SHA-256을 통합본과 비교했습니다. Atmel Studio 솔루션과 프로젝트 파일, STM32CubeIDE 설정과 `.ioc` 파일이 포함되어 있습니다.
- Linux의 Arm GNU 14.2.1 및 AVR GNU 14.2.0으로 통합 경로의 소스를 빌드했습니다. STM32 2개와 ATmega128의 `project02-intr`, `project03`, `test05_ADC`, `test06-UART`에서 새 ELF 및 HEX를 생성했습니다. GCC 14 호환을 위해 일부 기존 C 진단은 경고로 유지했고, `project03`의 `newtest.h` 대소문자 차이는 빌드 출력 디렉터리의 별칭으로 처리했습니다.
- ATmega128 `test01`은 `INIT_PORT` 및 `INIT_INT0`의 정의가 없어 링크에 실패했습니다. 이 프로젝트에 포함된 기존 HEX는 이번 빌드에서 생성된 파일과 구분해야 합니다.
- Windows IDE, AVR용 XC8 및 실제 보드에서의 실행은 검증하지 않았습니다. 플래싱, 타이머 타이밍, ADC 입력, UART 송수신과 인터럽트 동작은 하드웨어에서 확인해야 합니다.
