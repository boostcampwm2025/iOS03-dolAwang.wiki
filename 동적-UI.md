


> [!NOTE]  
> - **MirroringBooth**는 동일한 컴포넌트를 기반으로 **iPhone, iPad, Mac**에서 사용되는 앱입니다.  
> - 최근 **iPad 업데이트**로 iPad에서도 앱 **창/화면 크기 조절**이 가능해졌습니다.  
> - 또한 **Mac**에서도 **창 크기 조절**이 가능하여, 크기 변화에 따라 UI가 **동적으로 구성**되어야 합니다.  
> - 이러한 이유로 **반응형 UI**를 구성하게 되었습니다.

## 0. GeometryReader
<img width="939" height="466" alt="image" src="https://github.com/user-attachments/assets/c8127609-aecf-49ea-ba68-b6fbfc37f14f" />

- **부모 뷰가 자식에게 제공하는 실제 레이아웃 크기/좌표 정보**를 읽을 수 있게 해주는 컨테이너 뷰
- 보통 **가능한 한 큰 공간을 차지하려는 성질**이 있어 의도치 않게 레이아웃이 커질 수 있어 `frame`/`alignment`로 범위를 제한하는 형태를 많이 사용합니다
- **GeometryProxy** 타입의 클로저를 받아와서 `size`, `frame` 등의 측정 요소를 사용할 수 있습니다

## 1.  VStack vs HStack
```swift
  // ModeSelectionView
GeometryReader { proxy in
	if proxy.size.width > proxy.size.height {
		HStack(spacing: 40) {
			firstCard
			secondCard
		}
		.frame(
			width: proxy.size.width,
			height: proxy.size.height
		)
	} else {
		VStack(spacing: 20) {
			firstCard
			secondCard
		}
		.frame(
			width: proxy.size.width,
			height: proxy.size.height
		)
	}
}
```
- **GeometryProxy**의 size 변수에는 `width(너비)`, `height(높이)` 변수가 있어 `width` 가 `height` 가 클 경우 가로 형태로 뷰를 구성하였습니다
- 그에 따라 SwiftUI의 `HStack` 과 `VStack` 을 각각 적용하여 컴포넌트를 배열 형태를 구성합니다
<table>
<tr>
<td><img alt="image" src="https://github.com/user-attachments/assets/36d32a10-72af-4b0b-a727-83cc95ab9e4f" /></td>
<td><img alt="image" src="https://github.com/user-attachments/assets/d0d0d33e-e9b5-4f20-bf4f-db94bdc0871f" /></td>
</tr>
<tr>
<td align="center">가로</td>
<td align="center">세로</td>
</tr>
</table>

## 2.  width vs height
```swift
// RemoteCaptureView
GeometryReader { geometry in
	let buttonSize = min(geometry.size.width, geometry.size.height) * 0.3
	CaptureButton(width: buttonSize) {
		advertiser.sendCommand(.capturePhoto)
	}
	.frame(maxWidth: .infinity, maxHeight: .infinity)
}
```
- `size` 의 `width`와 `height`를 비교하여 더 작은 값을 가져옵니다.
- 해당 값에 0.3을 곱하여 버튼의 크기가 뷰에 자연스럽게 구성됩니다
<table>
<tr>
<td><img alt="image" src="https://github.com/user-attachments/assets/0dfc1d0a-e1cd-4b8c-812b-da1fb83e72e9" /></td>
<td><img alt="image" src="https://github.com/user-attachments/assets/3a28619d-4d16-48a8-bf7e-6d25c1522376" />
</td>
</tr>
<tr>
<td align="center">가로</td>
<td align="center">세로</td>
</tr>
</table>

## 3. 이중 GeometryReader
```swift
// SelectionCard
struct SelectionCard: View {
	@State private var descriptionTruncated: Bool = false
	// ...
	    if !descriptionTruncated {
			DescriptionLabel(description: description)
				.modifier(
					TruncationDetectionModifier(
						text: description,
						lineLimit: 2,
						isTruncated: $descriptionTruncated
					)
				)
		}
	// ...	
}

// TruncationDetectionModifier
private struct TruncationDetectionModifier: ViewModifier {
    let text: String
    let lineLimit: Int
    @Binding var isTruncated: Bool
	
	func body(content: Content) -> some View {
		content
			.lineLimit(lineLimit)
			.background(
				GeometryReader { proxy in
					DescriptionLabel(description: text)
						.lineLimit(nil)
						.fixedSize(horizontal: false, vertical: true)
						.opacity(0)
						.background(
							GeometryReader { fullTextProxy in
								Color.clear.onAppear {
									isTruncated = fullTextProxy.size.height > proxy.size.height
								}
								.onChange(of: proxy.size.height) {
									isTruncated = fullTextProxy.size.height > proxy.size.height
								}
								.onChange(of: fullTextProxy.size.height) {
									 isTruncated = fullTextProxy.size.height > proxy.size.height
								}
							}
						)
				}
			)
	}
}
```
- `isTruncated`는 같은 텍스트를 `lineLimit` 적용된 뷰와 적용되지 않은 숨김 뷰를 **동시에 레이아웃**한 뒤, **두 높이**를 `GeometryReader`로 측정해 비교합니다.  
- 펼친 높이(`fullTextProxy.size.height`)가 제한된 높이(`proxy.size.height`)보다 크면 `isTruncated = true`로 업데이트되어 잘려야 하는 것으로 판단합니다.
- 이 비교는 최초 `.onAppear`에서 1번 수행되고, 이후 두 높이 값이 바뀌는 경우 `.onChange`로 다시 계산됩니다.  
- 현재 `SelectionCard`는 `descriptionTruncated == true`가 되면 `if !descriptionTruncated` 조건으로 설명 텍스트를 **렌더링에서 제거**합니다.

## 4. Dynamic Font
```swift
// PoseOverlay
GeometryReader { geometry in
	let currentSize = min(120, geometry.size.width / 8)
	let nextSize = min(80, geometry.size.width / 12)
	// iPad mini의 너비 687을 기준으로 작으면서, 가로모드인 경우 컴팩트 버전
	let isCompact = geometry.size.height < 687 && geometry.size.width > geometry.size.height

	if let current = poses.first {
		PoseCardView(
			with: current,
			in: currentSize,
			isCurrent: true,
			isCompact: isCompact
		)
		// ...
	}
}

struct PoseCardView: View {
    private let isCurrent: Bool
    private let pose: Pose
    private let width: CGFloat
    private let isCompact: Bool

    init(
        with pose: Pose,
        in width: CGFloat,
        isCurrent: Bool,
        isCompact: Bool
    ) {
		// ... 
	}

    var body: some View {
        ZStack {
            poseCard
            .padding()
            .background {
                RoundedRectangle(cornerRadius: 15)
                    .fill(.black)
                    .opacity(isCurrent ? 0.3 : 0.8)
            }
            .opacity(isCurrent ? 0.6 : 0.3)
        }
    }

    @ViewBuilder
    private var poseCard: some View {
        let emojiSize: CGFloat = isCurrent ? max(40, (width / 2)) : width / 2
        let descriptionFont: CGFloat = isCurrent ? max(12, (width / 8)) : width / 8

        VStack(spacing: 0) {
            Text(pose.emoji)
                .font(.system(size: emojiSize))
                .frame(height: emojiSize + 8)

            Group {
                if isCompact {
                    Text(pose.summary)
                } else {
                    Text(pose.presentableText)
                        .frame(height: descriptionFont * 5)
                        // ...
                }
            }
            .font(.system(size: descriptionFont).bold())
            // ...
        }
        .frame(maxWidth: isCurrent ? max(80, width) : width)
    }
}


```
- `PoseOverlay`는 `GeometryReader`에서 화면 너비로 `currentSize`를 계산해 현재 카드와 다음 카드에 각각 `width`로 전달합니다.  
- 높이/너비 조건으로 `isCompact`를 결정해 `PoseCardView`에 넘기며 이 값이 `true`면 설명은 `pose.summary`만 표시되고 `false`면 `pose.presentableText`가 `descriptionFont * 5` 높이, `lineLimit(4)`로 렌더링됩니다.  
- `PoseCardView`에서 `emojiSize`는 현재 카드(`isCurrent == true`)일 때 `max(40, width/2)`로 최소 40을 보장하고, 다음 카드(`false`)는 `width/2` 그대로라서 `PoseOverlay`가 준 `currentSize`/`nextSize`에 비례해 달라집니다.  
`descriptionFont`도 동일하게 현재 카드는 `max(12, width/8)`로 최소 12를 보장하고, 다음 카드는 `width/8` 그대로이며 `PoseOverlay`의 크기 계산 결과가 글자 크기에 반영됩니다.  
- 현재 카드는 `.frame(maxWidth: max(80, width))`로 최소 폭 80을 보장하고, 다음 카드는 전달받은 `width` 그대로이며 `PoseOverlay`에서는 다음 카드를 `offset(x: currentSize + 20)`으로 현재 카드 오른쪽 아래에 배치합니다.

## 공식 문서
[GeometryReader](https://developer.apple.com/documentation/swiftui/geometryreader)

[GeometryProxy](https://developer.apple.com/documentation/swiftui/geometryproxy)

[lineLimit](https://developer.apple.com/documentation/swiftui/environmentvalues/linelimit)


