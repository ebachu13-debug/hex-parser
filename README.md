# HEX → Signed / Unsigned

16진수를 입력하면 I2 / I4 / I8 (signed), U2 / U4 / U8 (unsigned) 값으로 즉시 변환해 보여주는 단일 페이지 웹앱.

- iPhone / Galaxy / Windows 브라우저 대응 (반응형, 다크 모드)
- `0x` 접두어, 공백, `_` `:` `-` 구분자 허용
- Big / Little Endian 전환
- 모바일용 HEX 키패드
- 64비트 정밀도(BigInt)
- 입력이 타입 크기보다 길면 하위 바이트만 사용하고 "잘림" 표시

GitHub Pages: https://ebachu13-debug.github.io/hex-parser/
