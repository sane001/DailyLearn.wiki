Welcome to the DailyLearn wiki!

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

