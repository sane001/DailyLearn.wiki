Welcome to the DailyLearn wiki!

    class func constraintsWithVisualFormat(_ format: String,
                                       options opts: NSLayoutFormatOptions,
                                    metrics metrics: [NSObject : AnyObject]?,
                                        views views: [NSObject : AnyObject]) -> [AnyObject]

 * format : VFL문자열을 전달
 * opts : VFL 내에서 참조하고 있는 뷰의 정렬 방식을 지정하는데 사용된다.
 * metrics : 

# 2016. 07. 28
* VFL(Auto Layout’s Visual Format Language)
[참고 사이트](https://www.raywenderlich.com/110393/auto-layout-visual-format-language-tutorial)
![VFL ](https://cdn1.raywenderlich.com/wp-content/uploads/2015/07/VisualFormatLanguageOptionsImage.png)

1. 제약조건의 방향 (필수 아님)
 * H: horizontal 
 * V: vertical
 * Not specified: Auto Layout defaults to horizontal orientation.

2. Leading connection to the superview(필수 아님), 시작하는 부분
 * superView와 view 사이의 top edge (vertical)
 * superView와 view 사이의 leading edge (horizontal)

3. 사용할 뷰 (필수)

4. 연결된 다른 뷰(필수 아님)

5. Trailing connection to the superview (필수 아님), 끝나는 부분
 * superView와 view 사이의 bottom edge (vertical)
 * superView와 view 사이의 trailing edge (horizontal)

* ? layout string 내에서 필수아님
* * layout string 내에서 0~n 번 나타남.

## Available Symbols
 * |   : superview
 * -   : 표준 간격 (일반적으로 8 points, superview의 edge가 변경되었을때 바뀔 수 있음)
 * ==  : equal widths (생략 가능)
 * -20- : 비표준 간격 (20 points)
 * <= : 작거나 같다.
 * >= : 크거나 같다.
 * @250 : 제약조건 우선순위, 0에서 1000 사이의 숫자 
  * 250 : 중요도가 낮은
  * 750 :  중요도가 높은
  * 1000 : 필수 

## Layout Options
 * view 

## NSLayoutFormat Options Quick Reference
자주 사용
 * .AlignAllCenterX -- align interface elements using NSLayoutAttributeCenterX.
 * .AlignAllCenterY -- align interface elements using NSLayoutAttributeCenterY.
 * .AlignAllLeading -- align interface elements using NSLayoutAttributeLeading.
 * .AlignAllTrailing -- align interface elements using NSLayoutAttributeTrailing.
사용
 * .AlignAllLeft -- align interface elements using NSLayoutAttributeLeft.
 * .AlignAllRight -- align interface elements using NSLayoutAttributeRight.
 * .AlignAllTop -- align interface elements using NSLayoutAttributeTop.
 * .AlignAllBottom -- align interface elements using NSLayoutAttributeBottom.
 * .AlignAllBaseline -- align interface elements using NSLayoutAttributeBaseline.