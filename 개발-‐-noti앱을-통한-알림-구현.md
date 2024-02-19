celery와 channels를 이용해서 알림 기능을 만들려고 했다.

근데 잘 안된다...살려줘...

### channels

channels로 웹소켓 연결하는 것도 우여곡절이 많았다.

```python
websocket_urlpatterns = [
    re_path(r'ws/noti/', consumers.NotiConsumer.as_asgi()),
]
```

가장 큰 의문인데. r'ws/noti/',부분에 /ws/noti/가 아니라 ws/noti/여야 잘 작동한다. 왤까...

일단 연결 자체는 성공했지만. 아직 멀었다.

### celery


celery또한 그렇다...지금도 안된다.

celery [winerror 10061] 대상 컴퓨터에서 연결을 거부했으므로 연결하지 못했습니다. 라는 문구가 뜨길래. 혹시 관리자 권한으로 파이참을 실행하지 않아서 생긴 권한 문제 인가 싶었지만 아니었다.

답은
```python
app = Celery('panicTodo', broker='redis://localhost:6379/1')
```
Celery 뒤에 브로커를 안넣어서 그랬다! 아마 기본적인 내용이었겠지만 문서를 보기가 영 힘든지라 알기 어려웠다.

다만 celery에 넣은 코드가 작동하지 않는 듯해서 난관을 겪는 중이다.