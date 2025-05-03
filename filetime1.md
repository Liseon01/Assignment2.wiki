# filetime1

text1.txt의 최종 수정 시간을 가져와서 사람이 읽을 수 있는 시간 구조체로 변환합니다.

## 동작

- stat1.st_mtime 값을 localtime() 함수로 변환합니다.
