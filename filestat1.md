# filestat1

text1.txt 파일의 메타데이터를 읽어오는 함수입니다.

## 동작

- stat() 시스템 콜을 사용하여 파일 정보를 가져옵니다.
- 파일이 존재하지 않을 경우 perror()로 에러를 출력합니다.

## 예외 처리

- 파일이 없을 때: stat error for text1.txt
