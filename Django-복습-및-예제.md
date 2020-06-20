# What We Learned ...
### Web Application

<img width="970" alt="Screen Shot 2020-06-19 at 2 34 45 AM" src="https://user-images.githubusercontent.com/42382027/85091852-61a4a100-b223-11ea-909b-9116e74e0eea.png">

<img width="970" alt="Screen Shot 2020-06-19 at 2 35 45 AM" src="https://user-images.githubusercontent.com/42382027/85091855-636e6480-b223-11ea-9bcc-9dfb87697f87.png">

## MTV
<img src="http://1.bp.blogspot.com/-8lXU9M4m_sk/VWWMHFSSLOI/AAAAAAAAAEI/fL_JeVFMuCM/s640/djangoExample.png," alt="django flow"/>

## URL - RESTFul API

RESTFul API란 무엇일까요?  Representational State Transfer의 줄임말로서, HTTP의 설계 우수성이 제대로 사용되지 않고 있는 것을 보고 안타까움을 느낀 로이필딩이라는 사람이 웹의 장점을 최대한 활용하기 위해 소개한 방법입니다.

RESTFul API는 크게 세가지 부분으로 이루어져있는데요, 

- 자원(Resource) - URL
- 행위(Verb) - HTTP METHOD
- 표현(Representations)

위 구성요소를 가지고 API를 디자인할 때, 핵심내용은 다음과 같습니다.

**첫 번째,** <span style='color:tomato'>URI는 정보의 자원을 표현해야 한다.</span>
**두 번째,** <span style='color:tomato'>자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현한다.</span>

<img width="888" alt="Screen Shot 2020-06-19 at 10 59 14 AM" src="https://user-images.githubusercontent.com/42382027/85092619-07a4db00-b225-11ea-9dd1-2559576c253c.png">

우리가 urls.py에 매핑하는 url들은 리소스와 식별자만으로 표현해야 합니다.

``` python
urlpatterns = [
    path('', views.index, name='index'),
    path('new/',views.new,name='new'),
    path('<int:id>', views.show, name='show'),
    path('<int:id>/edit',views.edit, name='edit'),
    path('<int:id>/delete',views.delete,name='delete'),
]
```

``` python
# 특정 feed를 수정하는 행위
'/feeds/<int:pk>/edit'   # edit라는 동사가 들어있으므로 잘못된 설계

PUT '/feeds/<int:id>'    # HTTP 메서드(행위)와 함께 자원과 식별자로만 URL을 설계, rest api

```

그렇다면 지난 세미나에서 매핑한 url들 중 동사를 없애고 Restful한 api로 만들어볼 수 있을까요?



``` python
# 특정 피드의 모든 댓글을 불러오는 행위
path("/feeds/<int:id>/comments/", show_comments, name='show_comments')      

# 특정 피드에 댓글을 새로 다는 행위
path("/feeds/<int:id>/comments/", create_comments, name='create_comments')  # URL 중복!
```

rest api방식으로 url을 설계하게 되면 장고에서는 하나의 url에 매핑된 함수가 여러 개가 되어버리기 때문에 오류가 발생하게 됩니다. 그래서 장고에서는 rest api를 설계하기 위해서는 restframework 이라는 프로젝트를 다운받아서 사용해야 합니다.

``` python
# rest-framework를 사용했을 때 view 방식
class Comments(APIView):

    ## ...

    def get(self, request, feed_id):
        ##...
        ## 특정 피드의 모든 댓글을 불러오는 로직
        ##...
        
    def post(self, request, feed_id):
        ##...
        ## 댓글을 새로 생성하는 로직
        ##...
```

[Django Rest-Framework 공식문서](https://www.django-rest-framework.org/)

>  사용법은 공식문서에 잘나와있으니, 나중에 개발하실 때 한번 적용해보세요. rest-framework을 사용하지않아도 url과 모델을 잘 설계하면 충분히 구현할 수 있지만, 모델들이 많아지면 복잡도를 줄이면서 url설계하는데 많은 도움이 됩니다.!!  요즘은 장고와 rest framework는 거의 필수다시피 사용하니 참고해서 사용해보아요.

## 예제 프로젝트

간단한 BookStore 예제를 통해서 지금까지 배운 내용들을 적용해 봅시다.

### 기능 목록

- [ ] 책 관리 기능
  - [ ] 책 등록, 목록 조회
- [ ] 저자 관리 기능
  - [ ] 저자 등록, 목록 조회
- [ ] 회원 관리 기능
  - [ ] 회원 가입, 목록 조회
- [ ] 장바구니 기능 (M:N)
  - [ ] 회원은 여러 권의 책을 선택할 수 있다.
  - [ ] 하나의 책은 여러 명의 회원에게 선택될 수 있다.
  - [ ] 주문한 책 수량만큼 재고를 감소시킨다.

### 프론트 페이지

- [ ] [부트스트랩 사용](https://getbootstrap.com/)

```
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
```

-  html 헤더에 위와 같은 Link를 추가합니다.
- class 이름을 기준으로 미리 만들어진 css 속성을 사용할 수 있습니다.

---

### 프로젝트 시작

- 프로젝트 생성 : `django-admin startproject bookstore`
- 애플리케이션 생성 : `django-admin startapp store` 
- store 앱 위에서 진행합니다.



### 프로젝트 메인 화면
<img width="862" alt="Screen Shot 2020-06-18 at 11 39 08 PM" src="https://user-images.githubusercontent.com/42382027/85092003-b811df80-b223-11ea-96cb-6c586dcc25c4.png">

### <span style='color:Blue'>저자 & 책 CREATE, READ</span>

#### 모델 분석

<img width="897" alt="Screen Shot 2020-06-18 at 9 28 13 PM" src="https://user-images.githubusercontent.com/42382027/85092055-d2e45400-b223-11ea-8221-08e515684378.png">

#### 테이블 분석

<img width="847" alt="Screen Shot 2020-06-18 at 11 29 08 PM" src="https://user-images.githubusercontent.com/42382027/85092057-d4158100-b223-11ea-9325-edd5156902aa.png">

#### <span style='color:tomato'>models.py</span>

``` python
class Author(models.Model):
    name = models.CharField(max_length=20, blank=False, null=False)

    def __str__(self):
        return self.name
      
class Book(models.Model):
    title = models.CharField(max_length=30, blank=False, null=False)
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="book")
    stock_quantity = models.IntegerField()

    def __str__(self):
        pass
```



#### <span style='color:tomato'>urls.py</span>

``` python
# store/urls.py

urlpatterns = [
    path('author/create/', create_author, name="create_author"),  # 저자 등록
    path('author/list/', list_author, name="list_author"),        # 저자 목록
    path('books/create/', create_book, name="create_book"),       # 책 등록
    path('books/list/', list_book, name="list_book"),             # 책 목록
]
```



#### <span style='color:tomato'>views.py</span>

``` python
def index(request):
    return render(request, "store/index.html")

def create_author(request):
    if request.method == 'POST':
        Author.objects.create(name=request.POST['name'])
        return redirect("/")
    return render(request, "store/author-form.html")

def list_author(request):
    authors = Author.objects.all()
    return render(request, "store/author-list.html", {"authors": authors})

def create_book(request):
    if request.method == 'POST':
        title = request.POST['title']
        author_id = request.POST['author']
        stock_quantity = request.POST['stockQuantity']
        
        Book.objects.create(title=title, author_id=author_id, stock_quantity=stock_quantity)
        return redirect("/")
    authors = Author.objects.all()
    return render(request, "store/book-form.html", {"authors": authors})

def list_book(request):
    books = Book.objects.all()
    return render(request, "store/book-list.html", {"books": books})
```

#### <span style='color:tomato'>admin.py</span>

``` python
@admin.register(Book)
class BookAdmin(admin.ModelAdmin):
    list_display = ['id', 'title', 'author', 'stock_quantity']


@admin.register(Author)
class AuthorAdmin(admin.ModelAdmin):
    list_display = ['id', 'name']
```

### <span style='color:blue'>회원 가입 & 로그인</span>

#### 모델 분석

<img width="805" alt="Screen Shot 2020-06-19 at 12 05 42 AM" src="https://user-images.githubusercontent.com/42382027/85092153-1212a500-b224-11ea-811f-ba45d993f519.png">

- `django-admin startapp accounts` 
- accounts 앱에서 Member class 생성
- django가 제공하는 User 모델과 `OneToOne` 관계 매핑

#### <span style='color:tomato'>models.py</span>

``` python
from django.contrib.auth.models import User
from django.db import models


class Member(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name="member")
    phone_number = models.CharField(max_length=20, blank=True, null=True)
```

#### <span style='color:tomato'>admin.py</span>

``` python
@admin.register(Member)
class Member(admin.ModelAdmin):
    list_display = ['id', 'phone_number']
```

#### <span style='color:tomato'>urls.py</span>

``` python
urlpatterns = [
    path('signup/', signup, name="signup"),  # 회원가입
    path('members/list/', list_member, name="list_member"),   # 회원 목록
]
```

#### <span style='color:tomato'>views.py</span>

``` python
def signup(request):
    if request.method == 'POST':
        if request.POST['password1'] == request.POST['password2']:
            email = request.POST['email']
            username = request.POST['username']
            password = request.POST['password1']
            phone_number = request.POST['phone-number']

            user = User.objects.create_user(email=email, username=username, password=password)
            user.member.phone_number = phone_number
            user.save()

            auth.login(request, user)
            return redirect("/")
    return render(request, "accounts/signup.html")
  
  
def list_member(request):
    members = Member.objects.all()
    return render(request, "accounts/members_list.html", {"members": members})
```

- 회원 가입 함수와 전체 회원 목록을 조회하는 함수 구현
- login, logout은 장고가 제공해주는 url을 사용



### <span style='color:blue'>주문 등록 & 조회</span>

#### 도메인 분석
<img width="725" alt="Screen Shot 2020-06-19 at 1 13 03 AM" src="https://user-images.githubusercontent.com/42382027/85092300-5d2cb800-b224-11ea-91eb-0a7f6b4089aa.png">

<img width="844" alt="Screen Shot 2020-06-19 at 3 23 04 AM" src="https://user-images.githubusercontent.com/42382027/85092555-dcba8700-b224-11ea-88f7-3417c2139ce7.png">

#### 테이블 분석
<img width="948" alt="Screen Shot 2020-06-19 at 2 01 22 AM" src="https://user-images.githubusercontent.com/42382027/85092321-69187a00-b224-11ea-915c-73f72783d426.png">

#### <span style='color:tomato'>models.py</span>

``` python
# store/models.py
# 추가 +++

class MemberBook(models.Model):
    member = models.ForeignKey(Member, on_delete=models.CASCADE, related_name="books")
    book = models.ForeignKey(Book, on_delete=models.CASCADE, related_name="members")
    count = models.IntegerField(default=0)

```

#### <span style='color:tomato'>admin.py</span>

``` python
@admin.register(MemberBook)
class MemberBookAdmin(admin.ModelAdmin):
    list_display = ['id', 'member', 'book']
```



#### <span style='color:tomato'>urls.py</span>

``` python
# store.urls.py
# 추가 ++++

urlpatterns = [
    path('author/create/', create_author, name="create_author"),
    path('author/list/', list_author, name="list_author"),
    path('books/create/', create_book, name="create_book"),
    path('books/list/', list_book, name="list_book"),

    path('orders/create/', create_order, name="create_order"),  # 추가, 주문 생성
    path('orders/list/', list_order, name="list_order")         # 추가, 주문 목록 조회
]
```



#### <span style='color:tomato'>views.py</span>

``` python
# store/views.py
# 추가 ++++

def create_order(request):
    if request.method == 'POST':
        book_id = request.POST['book']
        count = request.POST['count']
        member = request.user.member
        MemberBook.objects.create(member_id=member.id, book_id=book_id, count=count)

        target_book = Book.objects.get(id=book_id)
        target_book.stock_quantity -= int(count)
        target_book.save()
        return redirect("/")

    books = Book.objects.all()
    return render(request, "store/order-form.html", {"books": books})


def list_order(request):
    orders = MemberBook.objects.all()
    return render(request, "store/order-list.html", {"orders": orders})
```


---
## 과제 공지
- 다음 부터 자바스크립트 강의가 시작됩니다. 그 전에 [코드카데미 자바스크립트 기초 과제](https://www.codecademy.com/learn/introduction-to-javascript)를 최소 ch9까지 필수로 완료해주세요.
- 오늘 발표한 본인 아이디어를 기반으로 기획서 markdown으로 작성해서 깃헙에 업로드 해주세요. 매주 기획서 관련 과제가 나갈 예정이고, 이를 기반으로 최종 팀빌딩 전까지 기획서를 업데이트해주시면 됩니다. (이번 주 기획서에 반드시 들어가야할 내용 : 서비스 개요, 핵심 기능, 간단한 시장 조사(비슷한 서비스 있는지, 차별점 등))
<img src="https://user-images.githubusercontent.com/42382027/85191905-8ec48280-b2fb-11ea-9f43-95afda8f4549.png" width="500"/>

- [선택과제] 오늘 BookStore 실습을 해보고 싶은 분들은 [여기서](https://github.com/yeonnseok/django-study/tree/bookstore-sample) 해당 저장소를 클론받은 후에 진행해주세요. 실습은 자유입니다. 
- [선택과제] 오늘 배운 모델 설계 방식으로 본인의 아이디어 기획에 해당하는 모델들을 설계하고 관계 그래프를 그려보세요. 테이블까지 해보면 더 좋구요!
    - UML이나 ERD 다이어그램을 그리는 여러 사이트가 있지만 무료이고 사용법이 간단한 [draw.io](https://app.diagrams.net/)를 추천드립니다. 