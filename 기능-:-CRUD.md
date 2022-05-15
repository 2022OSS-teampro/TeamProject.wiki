## Create 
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

## Read
  > 예약자의 정보를 읽어서 출력하는 함수 , 예약자의 리스트 함수와 함께서 사용
```C
void readReseveration(Reseveration s){
    printf("%s %d %s %s", s->name, s->phone_no, s->space, s->during);
};
```


## Update
  > 예약자 정보 수정(업데이트)에 사용되는 함수

```C
int updateReseveration(Reseveration *s){
    printf("\n");
    printf("이름: ");
    scanf(" %[^\n]s",s->name);

    printf("전화번호 뒷자리: ");
    scanf("%d",&s->phone_no);

    printf("예약 자리: ");
    scanf(" %[^\n]s",s->space);
  
    printf("예약 시간: ");
    scanf(" %[^\n]s",s->during);
  
    printf("==> 수정됨!\n");
    return 1;
};

```


## Delete
  > 예약자 정보 삭제에 사용되는 함수
```C
int deleteReseveration(Reseveration *s){
    s->phone_no=-1;
    printf("==> 삭제됨!\n");
    return 0;
};
```

- - -
## list 함수
> 다중 데이터구조를 처리하기 위한 함수 , 예약자 리스트를 출력하는 부분이다
```C
void list(Reseveration *s,int count){
    printf("No. 이름 | 전화번호 | 자리 | 예약 기간\n");
    for(int i = 0; i < count ; i++){
        if(s[i].phone_no == -1) continue;
        printf("%2d.", i+1);
        readReseveration(&s[i]);
    }
    printf("\n");
}
```

## selectDataNo 함수
> 데이타 번호 선택에 사용되는 함수 (Delete, Update 에 사용)
```C
int selectDataNo(Reseveration *s, int count){
    int no;
    list(s,count);
    printf("번호는 (취소:0)?");
    scanf("%d",&no);
    getchar();
    return no;
}
```

## saveData 함수
> 파일 저장에 사용되는 함수
```C
void saveData(Reseveration *s, int count){
    FILE *fp;

    fp = fopen("reservation_list.txt","wt");
    for(int i = 0 ; i < count ; i++){
        fprintf(fp, "%s|%d|%s|%s",s[i].name,s[i].phone_no,s[i].space,s[i].during);
    }

    fclose(fp);
    printf("=> 저장됨!\n");
}
```

## loadData 함수
> 파일 로드에 사용되는 함수
```C
int loadData(Reseveration *s){
    int i;
    FILE *fp = fopen("reservation_list.txt", "rt");
    if(fp == NULL){
        printf("=> 파일 없음\n");
        return -1;
    }
    else{
        for(i = 0 ; i < 100 ; i++){
            fscanf(fp, "%s", s[i].name);
            fscanf(fp, "%d", &s[i].phone_no);
            fscanf(fp, "%s", s[i].space);
            fscanf(fp, "%s", s[i].during);
        }
        printf("=> 로딩 성공!\n");
        return 0;
    }
    fclose(fp);
}
```


## searchName 함수
> 예약자 이름 검색에 사용되는 함수
```C
void searchName(Reseveration *s, int count){
    int scnt = 0;
    char search[20];

    printf("검색: ");
    scanf("%s", search);

    printf("No. 이름 | 전화번호 | 자리 | 예약 기간\n");
    printf("=====================================\n");
    for(int i = 0; i< count; i++){
        if(s[i].phone_no == -1) continue;
        else if(strstr(s[i].name, search)){
            printf("%2d.", i+1);
            readReseveration(&s[i]);
            scnt++;
        }
    if(scnt == 0) printf("==> 검색된 결과 없음.");
    printf("\n");
    }
}
```
