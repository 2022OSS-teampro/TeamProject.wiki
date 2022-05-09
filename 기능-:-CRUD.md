# CRUD

- Create 
  > 스터디 카페 예약하는 사람의 정보 추가하는 함수

```C
int addReseveration(Reseveration *s){
    printf("\n");
    printf("이름: ");
    scanf(" %[^\n]s",s->name);

    printf("전화번호 뒷자리: ");
    scanf("%d",&s->phone_no);

    printf("예약 자리: ");
    scanf(" %[^\n]s",s->space);
  
    printf("예약 기간: ");
    scanf(" %[^\n]s",s->during);
  
    printf("==> 추가됨!\n");
    return 1;
};
```

- Read
  > 예약자의 정보를 읽어서 출력하는 함수 , 예약자의 리스트 함수와 함께서 사용
```C
void readReseveration(Reseveration s){
    printf("%s %d %s %s", s->name, s->phone_no, s->space, s->during);
};
```