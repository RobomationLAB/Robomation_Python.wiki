# robomation 파이썬 API 메뉴얼

`robomation` 파이썬은 로보메이션(Robomation) 로봇과 AI 확장모듈을 위한 통합 파이썬 패키지입니다.  
햄스터 S, 햄스터, 삐오봇, 터틀, Beagle, 라쿤봇, 치즈스틱 등 로보메이션 로봇을 파이썬 코드로 제어하고,  
카메라·마이크 기반의 AI 인식 기능(얼굴/손/몸/사물/색깔/마커 인식, 음성 인식, 자율주행)을 손쉽게 사용할 수 있습니다.  

Windows / macOS / Chromebook 어느 환경에서든, VSCode 같은 파이썬 환경에서 바로 동작합니다.

<br>

이 문서는 `robomation` 파이썬 패키지를 활용해 로보메이션의 로봇들을 프로그래밍하는 방법을 소개합니다.  
우측 사이드바 목차에서 **도움말**을 보고싶은 **목차**를 선택하세요.  

코딩을 시작하기 전에, 먼저 [**시작하기에 앞서**](https://github.com/RobomationLAB/Robomation_Python/wiki/시작하기에-앞서)를 열람하시길 권장합니다.  

만약 파이썬 설치가 처음이라면, [**초보자를 위한 파이썬 설치 가이드**](https://github.com/RobomationLAB/Robomation_Python/wiki/초보자를-위한-파이썬-설치-가이드)를 클릭하세요.  

`robomation` 파이썬을 활용해 블록코딩 및 스크립트 코딩을 하고 싶다면, 🧩 [**RobomationLAB 바로가기**](https://robomationlab.com/BlockComposer)를 클릭하세요.  

<br>

## 설치

```bash
pip install -U robomation
```

<br>

## 지원 라이브러리

### 공통

- [유틸리티](utils)

### 로봇

- [햄스터 S](HamsterS)
- [햄스터](Hamster)
- [삐오봇](Pio)
- [터틀](Turtle)
- [비글](Beagle)
- [라쿤봇](RaccoonBot)
- [치즈스틱](CheeseStick)

### AI 확장모듈

- [음성 인식](ASR)
- [얼굴 찾기](FaceDetection)
- [상세하게 얼굴 찾기](DetailedFaceDetection)
- [나이, 성별, 표정](FaceExpression)
- [손 찾기](HandDetection)
- [몸 찾기](BodyDetection)
- [사물 찾기](ObjectDetection)
- [색깔 찾기](ColorDetection)
- [ArUco 마커 찾기](ArucoMarker)
- [카메라 자율주행하기](SelfDriving)

### 치즈스틱 확장모듈

- [스위치](CSD01)
- [RGB LED](CSD02)
- [로터리 퍼텐쇼미터](CSD03)
- [소리 센서](CSD07)
- [모터](CSD09)
- [조도 센서](CSD10)
- [HAT-010 5x5 매트릭스](HAT010)
- [HAT-022 터치 피아노](HAT022)
- [PID-13 조이스틱과 버튼](PID13)
- [PID-26 환경 센서](PID26)
- [네오픽셀](NeoPixel)

<br><br>

>이 설명서의 정보는 사전 통지 없이 변경될 수 있으며 로보메이션은 해당 정보에 어떠한 책임도 지지 않습니다.<br> 
로보메이션은 이 설명서에 나타날 수 있는 어떠한 오류에도 책임을 지지 않습니다.<br>
이 설명서에 명시적으로 표기된 경우를 제외하고, 이 설명서의 어떠한 내용도 로보메이션이 인명 또는 재산 손실,<br> 손상 또는 특정 목적에의 적합성에 대한 보장이나 보증을 하는 것으로 해석될 수 없습니다.<br>
로보메이션은 어떠한 경우에도 이 설명서와 여기에 설명된 제품을 사용하여 발생하는 우발적
또는 결과적 손해에 대해 책임을 지지 않습니다.<br>
로보메이션의 서면 승인 없이 이 설명서와 설명서의 일부를 재생산하거나 복사할 수 없습니다.<br>

><a href="https://www.robomation.net" target="_blank">www.robomation.net</a><br>
robomation version-0.1.7
