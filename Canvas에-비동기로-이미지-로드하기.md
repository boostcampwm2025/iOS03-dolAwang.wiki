> [!NOTE]
> [259번 이슈](https://github.com/boostcampwm2025/iOS03-dolAwang/issues/259),
> [317번 이슈](https://github.com/boostcampwm2025/iOS03-dolAwang/issues/317) 해결 스토리를 작성한 문서입니다


## 1. LocalAsyncImage 사용
### 의도
- 구현되어 있는 [LocalAsyncImage](https://github.com/boostcampwm2025/iOS03-dolAwang/blob/develop/mirroringBooth/mirroringBooth/Device/Mirroring/PhotoComposition/Component/LocalAsyncImage.swift) 를 그대로 사용하기 위해서
- Canvas가 규칙적인 형태로 구성되었기 때문에 `.offset` 모디파이어를 사용하면 구현도 쉬울 것이라고 생각함

### 코드
<details>
<summary>열기 / 닫기</summary>

```swift
import SwiftUI

struct PhotoFramePreview: View {
    let information: PhotoInformation

    var body: some View {
        GeometryReader { geometry in
            let size = geometry.size
            ZStack(alignment: .topLeading) {
                // 1. 프레임 (배경)
                if let frameImage = information.frame.image {
                    Image(uiImage: frameImage)
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                }

                // 2. 사진 슬롯들
                let slots = information.layout.frameRects().map { $0.denormalized(in: size) }
                ForEach(Array(zip(slots.indices, slots)), id: \.0) { index, slot in
                    Group {
                        if index < information.photos.count {
                            LocalAsyncImage(
                                url: information.photos[index].url,
                                slotAspect: slot.width / slot.height
                            )
                        } else {
                            RoundedRectangle(cornerRadius: 5)
                                .fill(information.frame == .white ? .gray : .white)
                        }
                    }
                    .frame(width: slot.width, height: slot.height)
                    .offset( x: slot.minX, y: slot.minY)
                }

                // 3. 날짜
                let (backgroundRect, textRect) = dateRects(parentSize: size)

                if let backgroundName = information.frame.dateBackgroundName,
                   let image = UIImage(named: backgroundName) {
                    let target = aspectFillRect(for: image.size, into: backgroundRect)
                        .insetBy(
                            dx: -(textRect.width * 0.35),
                            dy: -(textRect.height * 0.2)
                        )

                    Image(uiImage: image)
                        .resizable()
                        .frame(width: target.width, height: target.height)
                        .offset(x: target.minX, y: target.minY)
                }

                Text(formattedToday())
                    .foregroundStyle(information.frame.textColor)
                    .font(.system(size: dateFontSize(parentSize: size)).bold())
                    .frame(width: textRect.width, height: textRect.height, alignment: .topLeading)
                    .offset(x: textRect.minX, y: textRect.minY)
            }
        }
        .aspectRatio(information.layout.previewAspect, contentMode: .fit)
        .clipped()
    }

    private func formattedToday() -> String {
        Date().formatted(
            .dateTime.year(.defaultDigits)
            .month(.twoDigits)
            .day(.twoDigits)
        )
        .replacingOccurrences(of: "-", with: ".")
    }

    private func dateFontSize(parentSize: CGSize) -> CGFloat {
        max(parentSize.width, parentSize.height) * 0.03
    }

    private func measureDateTextSize(parentSize: CGSize) -> CGSize {
        let text = formattedToday()
        let font = UIFont.systemFont(
            ofSize: dateFontSize(parentSize: parentSize),
            weight: .bold
        )

        let attributes: [NSAttributedString.Key: Any] = [
            .font: font
        ]

        return (text as NSString).size(withAttributes: attributes)
    }

    private func dateRects(parentSize: CGSize) -> (CGRect, CGRect) {
        let normalizedOrigin = information.layout.dateOrigin()
        let dateOrigin = CGPoint(
            x: normalizedOrigin.x * parentSize.width,
            y: normalizedOrigin.y * parentSize.height
        )

        let textSize = measureDateTextSize(parentSize: parentSize)

        let padding: CGFloat = 4
        let backgroundRect = CGRect(
            x: dateOrigin.x,
            y: dateOrigin.y,
            width: textSize.width + padding * 2,
            height: textSize.height + padding
        )

        let textRect = CGRect(
            x: dateOrigin.x + padding,
            y: dateOrigin.y + padding / 2,
            width: textSize.width,
            height: textSize.height
        )

        return (backgroundRect, textRect)
    }

    private func aspectFillRect(for size: CGSize, into slot: CGRect) -> CGRect {
        guard size.width > 0, size.height > 0 else { return slot }

        let imageAspect = size.width / size.height
        let slotAspect = slot.width / slot.height

        if imageAspect > slotAspect {
            // 이미지가 더 가로로 김
            let height = slot.height // 높이는 슬롯에 딱 맞춤
            let width = height * imageAspect // 그 높이에 맞는 사진 너비로 확대
            let posX = slot.midX - width / 2 // 가운데 정렬(좌우 잘림이 대칭)
            return CGRect(x: posX, y: slot.minY, width: width, height: height)
        } else {
            // 이미지가 더 세로로 김
            let width = slot.width // 너비는 슬롯에 딱 맞춤
            let height = width / imageAspect // 그 너비에 맞는 사진 높이로 확대
            let posY = slot.midY - height / 2 // 가운데 정렬(상하 잘림이 대칭)
            return CGRect(x: slot.minX, y: posY, width: width, height: height)
        }
    }
}
```
</details>

### 기존 방식에 추가 혹은 수정된 부분
- LocalAsyncImage를 사용하여 뷰에 띄워주도록 구성했습니다
- `CGRect`를 사용하기 위해, iOS에서의 좌표 평면을 구성하기 위해 ZStack(alignment: .topLeading) 으로 구성
- `.offset(x:y:)` 모디파이어를 사용하여 각 컴포넌트 위치 이동

### 한계

<img alt="image" src="https://github.com/user-attachments/assets/a35d5fc8-3abc-44ab-83ff-1dd6ca986399" />

- 이미지를 선택하고 저장하려고 시도하면 선택했던 이미지들이 사라지는 현상이 발생했습니다
- Canvas 특성 상 비동기로 이미지를 불러오는 것이 지원되지 않는 것 같았습니다 ~~혹은 비동기 메서드가 호출되지 않는 것..?~~

## 2. Canvas + async 메서드 
### 의도
- 최소한의 변경으로 비동기 형태로 이미지를 불러올 수 있음

### 코드
<details>
<summary>열기 / 닫기</summary>

```swift
import SwiftUI

struct PhotoFramePreview: View {
    @State private var loadedPhotosByIndex: [Int: UIImage] = [:]
    private var photosTaskId: String {
        information.photos.map { $0.url.absoluteString }.joined(separator: "|")
    }
    let information: PhotoInformation

    var body: some View {
        GeometryReader { geometry in
            let size = geometry.size

            Canvas { context, _ in
                let canvas = CGRect(origin: .zero, size: size)

                // 1. 프레임 (배경)
                if let frameImage = information.frame.image {
                    let frameTarget = aspectFillRect(for: frameImage.size, into: canvas)
                    context.draw(Image(uiImage: frameImage), in: frameTarget)
                }

                // 2. 사진 슬롯들
                let slots = information.layout.frameRects().map { $0.denormalized(in: size) }
                for (index, slot) in slots.enumerated() {
                    context.drawLayer { layer in
                        layer.clip(to: Path(roundedRect: slot, cornerRadius: 5))

                        if let photo = loadedPhotosByIndex[index] {
                            let target = aspectFillRect(for: photo.size, into: slot)
                            layer.draw(Image(uiImage: photo), in: target)
                        } else {
                            layer.fill(
                                Path(roundedRect: slot, cornerRadius: 5),
                                with: .color(information.frame == .white ? .gray : .white)
                            )
                        }
                    }
                }

                // 3. 날짜
                let (resolvedText, textSize) = calculateDateViewSize(parentSize: size, with: context)
                let (backgroundRect, textRect) = dateRects(
                    parentSize: size,
                    resolvedText: resolvedText,
                    textSize: textSize
                )

                if let backgroundName = information.frame.dateBackgroundName {
                    if let image = UIImage(named: backgroundName) {
                        let target = aspectFillRect(for: image.size, into: backgroundRect)
                            .insetBy(
                                dx: -(textSize.width * 0.35),
                                dy: -(textSize.height * 0.2)
                            )
                        context.draw(Image(uiImage: image), in: target)
                    }
                }

                context.draw(resolvedText, in: textRect)
            }
        }
        .aspectRatio(information.layout.previewAspect, contentMode: .fit)
        .task(id: photosTaskId) {
            await preloadPhotos()
        }
    }

    @MainActor
    private func preloadPhotos() async {
        loadedPhotosByIndex.removeAll(keepingCapacity: true)

        await withTaskGroup(of: (Int, UIImage?).self) { taskGroup in
            for (index, photoInformation) in information.photos.enumerated() {
                let url = photoInformation.url
                taskGroup.addTask {
                    let image = await loadImage(url)
                    return (index, image)
                }
            }

            for await (index, image) in taskGroup {
                if let image {
                    loadedPhotosByIndex[index] = image
                }
            }
        }
    }

    private func loadImage(_ url: URL) async -> UIImage? {
        let loadedImage = await Task.detached(priority: .userInitiated) {
            UIImage(contentsOfFile: url.path(percentEncoded: false))
        }.value

        return loadedImage
    }

    /// Cliping 될 때 크기에 맞게 잘 잘리도록 전처리
    private func aspectFillRect(for size: CGSize, into slot: CGRect) -> CGRect {
        guard size.width > 0, size.height > 0 else { return slot }

        let imageAspect = size.width / size.height
        let slotAspect = slot.width / slot.height

        if imageAspect > slotAspect {
            // 이미지가 더 가로로 김
            let height = slot.height // 높이는 슬롯에 딱 맞춤
            let width = height * imageAspect // 그 높이에 맞는 사진 너비로 확대
            let posX = slot.midX - width / 2 // 가운데 정렬(좌우 잘림이 대칭)
            return CGRect(x: posX, y: slot.minY, width: width, height: height)
        } else {
            // 이미지가 더 세로로 김
            let width = slot.width // 너비는 슬롯에 딱 맞춤
            let height = width / imageAspect // 그 너비에 맞는 사진 높이로 확대
            let posY = slot.midY - height / 2 // 가운데 정렬(상하 잘림이 대칭)
            return CGRect(x: slot.minX, y: posY, width: width, height: height)
        }
    }

    /// 날짜 텍스트 뷰 생성 및 크기 계산
    private func calculateDateViewSize(
        parentSize: CGSize,
        with context: GraphicsContext
    ) -> (GraphicsContext.ResolvedText, CGSize) {
        // 1. 현재 날짜 계산 및 형식 정리
        let today = Date().formatted(
            .dateTime.year(.defaultDigits)
            .month(.twoDigits)
            .day(.twoDigits)
        ).replacingOccurrences(of: "-", with: ".")

        // 2. 텍스트 크기 계산 및 스타일 설정
        let fontSize = max(parentSize.width, parentSize.height) * 0.03
        let dateText = Text(today)
            .foregroundStyle(information.frame.textColor)
            .font(.system(size: fontSize).bold())

        // 3. 텍스트 뷰 크기 계산
        let resolvedText = context.resolve(dateText)
        let textSize = resolvedText.measure(in: CGSize(
            width: CGFloat.greatestFiniteMagnitude,
            height: CGFloat.greatestFiniteMagnitude
        ))

        return (resolvedText, textSize)
    }

    /// 날짜 배경 슬롯과 날짜 텍스트 슬롯 생성
    private func dateRects(
        parentSize: CGSize,
        resolvedText: GraphicsContext.ResolvedText,
        textSize: CGSize
    ) -> (CGRect, CGRect) {
        // 1. 날짜 입력 시작할 포인트 계산
        let normalizedOrigin = information.layout.dateOrigin()
        let dateOrigin = CGPoint(
            x: normalizedOrigin.x * parentSize.width,
            y: normalizedOrigin.y * parentSize.height
        )

        // 2. 배경 슬롯
        let padding: CGFloat = 4
        let backgroundRect = CGRect(
            x: dateOrigin.x,
            y: dateOrigin.y,
            width: textSize.width + padding * 2,
            height: textSize.height + padding
        )

        // 3. 텍스트 슬롯
        let textRect = CGRect(
            x: dateOrigin.x + padding,
            y: dateOrigin.y + padding / 2,
            width: textSize.width,
            height: textSize.height
        )

        return (backgroundRect, textRect)
    }
}
```
</details>

### 기존 방식에 추가 혹은 수정된 부분
- 이미지를 비동기로 불러옴

### 한계

<img alt="image" src="https://github.com/user-attachments/assets/a35d5fc8-3abc-44ab-83ff-1dd6ca986399" />

- 이미지를 선택하고 저장하려고 시도하면 선택했던 이미지들이 사라지는 현상이 발생했습니다
- Canvas 특성 상 비동기로 이미지를 불러오는 것이 지원되지 않는 것 같았습니다 ~~혹은 비동기 메서드가 호출되지 않는 것..?~~

## 3. 비동기로 이미지를 로드하는 객체 구현 및 적용 (최종)
- [해결 PR](https://github.com/boostcampwm2025/iOS03-dolAwang/pull/318)

### 기존 방식에 추가 혹은 수정된 부분
- Photo.imageData 계산 프로퍼티를 제거해 모델이 파일 I/O를 직접 수행하지 않도록 수정했습니다.
- PhotoImageLoader를 추가해 단일 이미지와 다중 이미지 로딩을 한 곳에서 처리하도록 구성했습니다.
- PhotoFramePreview는 [URL: UIImage] 상태를 사용해 이미 로드된 이미지를 재사용하고, 없는 이미지만 .task에서 비동기로 불러오도록 변경했습니다.
- PhotoComposer는 합성 렌더링 전에 필요한 이미지를 먼저 로드한 뒤 PhotoFramePreview에 전달하도록 수정했습니다.
- ResultView는 렌더링 결과 생성 시 await PhotoComposer.render(with:)를 호출하도록 변경했습니다.

4. ## 각 구현 방법에 대해 메모리 사용률 체크

<table>
<tr>
<td width="25%">

https://github.com/user-attachments/assets/9ceee994-b97f-4fa9-8e9b-c3837d4f70c2

</td>
<td width="25%">

https://github.com/user-attachments/assets/8bc77e57-515f-484d-81f1-b75db3ba2513 

</td>
<td width="25%">

https://github.com/user-attachments/assets/ba93c1f1-ce4d-41b0-8c73-2b101b23eec3

</td>
<td width="25%">

https://github.com/user-attachments/assets/7a62b25e-4e7c-4569-85f3-c58933c8d58f

</td>
<tr>
<td align="center">개선 전</td>
<td align="center">LocalAsyncImage  적용</td>
<td align="center">Canvas + async 메서드</td>
<td align="center">PhotoImageLoader 적용</td>
</tr>
</tr>