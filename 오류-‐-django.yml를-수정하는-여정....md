깃허브 액션에 재밌어보이는 걸 발견했다.

![image](https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/2e08323e-77d6-4c58-ac13-461286319636)

django를 github actions에서 지원하는 configure가 보여서 무심코 클릭했지만...오류의 향연이 시작됐다.

<img width="626" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/dbe02caa-42f5-4613-b3bb-3e07d7144344">

처음 나타난 에러.
이때는 requirements.txt를 추가해주기만 하면 될줄 알았지만 그 다음 에러가 다시 발생했다.

<img width="752" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/0098ab0b-cb49-4312-8e77-88aab840d29c">

갑자기 파이썬 버전을 3.1로 인식한것. 찾아보니 python-version: ['3.10'] 식으로 문자열로 넣어야 3.10버전을 인식한다.
python-version: [3.10]는 3.1로 인식했다. 아마 버전 인식에 float가 쓰이는 모양.

<img width="831" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/904f2271-3c5a-488e-8941-dc6385e889f7">

세번째 에러. 생각해보니 DJANGO_SECRET_KEY를 노출 시키지 않으려고 settings.py를 올리지 않았다.
인터넷을 뒤져보며 다시 분리하고 깃허브 시크릿을 통해 DJANGO_SECRET_KEY를 등록했다.

참고용 링크 [시크릿 키 분리](https://velog.io/@noyohanx/Django-Django-.env-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)

<img width="317" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/1e03d284-798b-4d47-90e3-fed6c0bf5c9a">

하지만 또다시 이어지는 실패...ㅠㅠ

<img width="737" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/f51051ef-f89b-442f-b260-b683b05d20ba">

echo "${{ secrets.DJANGO_SECRET_KEY }}" >> .env 를 이용해 .env파일을 만들었음에도 경로가 다른지 인식하지 못하는 상황...

```env
    - name: Run Tests
      run: |
        python manage.py test
      env:
        DJANGO_SECRET_KEY: ${{ secrets.DJANGO_SECRET_KEY }}
```

결국 밑에 env: 옵션을 넣어주는 것으로 해결했다!

<img width="604" alt="image" src="https://github.com/CloudFlavorKettle/panicTodo/assets/75537760/bffc1247-ec45-40da-b24e-e69f63b3cce0">

승리의 장면. 내가 해냈다!
