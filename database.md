## Database 구성

<div align="center">

![database_code](https://user-images.githubusercontent.com/45550607/85915320-51bf3980-b881-11ea-8fce-a11c34acf1fc.png)

</div>

▲ 프로젝트에서 단어의 리스트를 찾아오는 코드

- type의 keyword를 통해서 어떠한 리스트를 반환할 지 결정하게 됨

|   Name   |                         Explanation                          |
| :------: | :----------------------------------------------------------: |
| Idx(key) |                     각 단어의 고유 숫자                      |
|   word   |                          영어 단어                           |
|   mean   |                           한글 뜻                            |
|  Passed  | 단어 시험 정보(시험 응시 전/통과된 단어/틀린 단어)를 표시함. 이때 틀린 단어는 0으로 저장됨 |