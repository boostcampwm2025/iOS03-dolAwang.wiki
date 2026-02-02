## 기술 비교

### AsyncStream

- 이벤트를 소모하는 형식.
- 메모리 자동 정리 → `Task 취소`
- 일반적으로 뷰 .task에서 이벤트를 소모하며, 생명 주기를 함께 가져갈 수 있음.
    - 이벤트 관리 방식
    
    ```swift
    enum BrowserEvent {
        case deviceFound(NearbyDevice)
        case deviceLost(NearbyDevice)
        case captureCommand
        ... -> 11개..?
    }
    
    for await event in browser.events { ... }
    ```
    

### Combine(PassThroughSubject)

- 이벤트-소모자가 1:N. 하나의 이벤트가 여러 객체에 전달되어 트리거될 수 있음.
- 기존 코드 일부에서 사용하고 있음.
- 이벤트가 N개일 경우 합성 가능
- 코드도 읽기 좋음
- 각종 모디파이어 사용 가능

### Delegate

- 이벤트를 1:1 관계로 확실하게 정의 가능
- 사용 한다면.. 현재 프로젝트는 대부분 이벤트가 소모성이다.
- 이미 McSessionDelegate나 NearByServiceBrowserDelegate를 사용 중이기도 하니 통일성 측면에서 좋지 않을까?
- 또한 기존 콜백 방식에서 delegate로 전환 시 마이그레이션 비용이 최소로 될 것 같다.
- 다만, `weak` 로 매번 관리해야하는 점이 좀 안좋게 다가옴.
- delegate를 사용하기 위해서 `protocol`에 이벤트를 몽땅.. 정의하면 클로저 콜백과 다를 게 없어보임. → 기각
    
    ```swift
    protocol BrowserDelegate: AnyObject {
        func browser(_ browser: Browser, didFindDevice device: NearbyDevice)
        func browser(_ browser: Browser, didLoseDevice device: NearbyDevice)
        func browser(_ browser: Browser, didConnectDevice device: NearbyDevice)
        func browserDidReceiveCaptureCommand(_ browser: Browser)
        ... -> 11개..?
    }
    ```
    

### 클로저 콜백(Legacy)

- 외부(View OnAppear 등)에서 등록하고 호출하는 방식.
- onDisappear에서 제거하는 방식으로 운영하다 버그가 발생한 전적 있음.
- 코드 흐름 추적, 유지보수 난이도 매우 높음.

## 의사 결정

아래 사유를 근거로 AsyncStream을 활용하기로 결정.

- 본 리팩토링 작업으로 해결하고 싶은 것은 이벤트 처리로 인한 버그 예방.
- 코드 가독성을 높일 수 있는 선택지.
- 이벤트 정의를 `enum` 하나로 통합 가능. (필요하다면 분리도 가능.)
- 메모리 관리가 자동으로 이뤄짐.

## 코드 스타일

### 이벤트 Enum

- nested
    - 통일성
- 파일 분리
    - Advertiser의 `CameraDeviceCommand`
    - Browser의 `MirroringDeviceCommand` , `RemoteDeviceCommand`
        
        → 이 둘을 하나의 파일로 묶기
        
        → `SessionCommands` 로 통합..?
        
        ```swift
        // SessionCommands.swift
        
        enum CameraDeviceCommand { ... }
        enum MirroringDeviceCommand { ... }
        enum RemoteDeviceCommand { ... }
        ```
        

### AsyncStream 이벤트 이름

→ `BrowserEvents`

→ `AdvertiserEvents`
