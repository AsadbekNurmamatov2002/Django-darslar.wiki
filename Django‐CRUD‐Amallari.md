Django-darslar 
1-dars CRUD amallari funksiyalarda
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/c7feb414-400f-4393-86f9-8404456111dc)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/fa27079d-06b1-4673-95c2-cee33ce7d948)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/5cbf5ac8-0f8e-49f3-b17f-ae8b4b297043)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/78e379f9-db5d-4078-94cd-cc6ebc762055)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/bbba47d6-35fa-45e4-9423-39258741a549)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/889584f0-6dd5-4e5e-8355-d971e4771844)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/a4f8c14d-544b-4ec3-85d7-175d44a6ef10)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/2ef99113-9700-4632-96ad-ac8a5600b994)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/3e791a7b-af3e-4b91-814c-00a0ea913798)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/ac9a2d61-3842-49dc-a59f-9da34c5c4251)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/365d6588-a080-4ecb-8a5b-15004af52eb4)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/22b37aba-f7a1-40bd-9ddc-ee77cddf3ae7)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/b0ad77d9-aca4-4891-88be-d6a2b7b5f7c8)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/9c17c9e3-a1e0-4504-bf3f-810536955fa8)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/fad0c302-d9ad-4594-a835-55f9e17c1faf)
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/dffc4641-8b69-4556-80e0-287d9d8505bc)


# Django bilan elektron pochta xabarlarini yuboring

__1- qadam__
Django - Virtual muhit yaratish
- py -m venv myenv
- myenv\Scripts\activate.bat
- py -m pip install Django
- django-admin --version
- django-admin startproject myEmail
- cd myEmail
- py manage.py runserver
- CTRL+C
- py manage.py startapp myapp
- mkdir templates
- dir
- py manage.py runserver
- CTRL+C
- code .
>       INSTALLED_APPS = [
>        'django.contrib.admin',
>        'django.contrib.auth',
>        'django.contrib.contenttypes',
>        'django.contrib.sessions',
>        'django.contrib.messages',
>        'django.contrib.staticfiles',
>        'myapp.apps.MyappConfig',
>       ]
>
>     EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
>     EMAIL_HOST = 'smtp.gmail.com'
>     EMAIL_HOST_USER = 'o'zinggizni_emailingiz@gmail.com'
>     EMAIL_HOST_PASSWORD = 'XXXX XXXX XXXX XXXX' 
>     EMAIL_PORT = 587
>     EMAIL_USE_TLS = True

- EMAIL_HOST: SMTP server xosti; sukut bo'yicha - localhost
- EMAIL_PORT: SMTP porti; standart 25
- EMAIL_HOST_USER: SMTP serveri uchun foydalanuvchi nomi
- EMAIL_HOST_PASSWORD: SMTP serveri parol uchun
- EMAIL_USE_TLS: Transport Layer Security (TLS) xavfsiz ulanishidan yuklash kerakmi
- EMAIL_USE_SSL: yashirin TLS orqali ulanishdan yuborish kerakmi
>        EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'

- Agar siz SMTP serveridan foydalansangiz, settings.py fayliga sozlamani qoʻshish orqali Django- elektron pochta xabarlarini konsolga aytishingiz mumkin:

Brauzeringizda https://myaccount.google.com/ manzilini oching. Chapdagi menyuda nuqtalik-ni bosing. Siz .. qilasiz
ekranga qarang:
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/02a1104b-e248-41ec-a9e4-00ee3bb86922)
Google-ga kirish bloki ostida Ilova parollarini bosing. Ilova parollarini ko'ra olmasangiz, u
Hisobingiz uchun 2 bosqichli oʻrnatilmagan boʻlishi mumkin, hisobingiz tashkilot hisobi
standart Gmail hisobi oʻrniga, yoki siz Google'ning ishga tushirilgan himoyasini yoqdingiz. Ishonch hosil qiling
standart Gmail hisob qaydnomasidan yordam va Google hisobingiz uchun 2 bosqichli nazoratni faollashtirish. mumkin
qoʻshimcha maʼlumotni https://support.google.com/accounts/answer/185833 sahifasidan oling.
Ilova parollarini bosganingizda, siz ekranni ko'rasiz:
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/4e9913df-0ea2-41de-89ed-d1454fde645b)
Ilovani sozlash ochiladigan ro'yxatida Boshqa-ni tanlash.
Keyin, Blog nomini kiriting va tuzatishni GENERATE bosing:
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/124c846a-bd53-4796-b508-79bd3efc6d32)
sizga endi gneratsiya qilib berdi passwordni
![image](https://github.com/AsadbekNurmamatov2002/Django-darslar/assets/144318530/df9c2241-a3bb-4b68-b42f-e5c90ad834d5)
EMAIL_HOST_PASSWORD='XXXX XXXX XXXX XXXX' - X yozilgan joyga password ni qo'shing
__templates__ ga yangi post.html qo'shing
>          <!DOCTYPE html>
>          <html lang="en">
>           <head>
>             <meta charset="UTF-8">
>             <meta name="viewport" content="width=device-width, initial-scale=1.0">
>             <title>Document</title>
>           </head>
>           <body>
>            <form action="" method="POST">
>              {% csrf_token %}
>              <input type="text" name="name" required>
>              <input type="email" name="email" required>
>              <textarea name="message" id="" cols="30" rows="10" required></textarea>
>              <button type="submit"> bos</button>
>             </form>
>            </body>
>          </html>

__myEmail/urls.py__
>      from django.contrib import admin
>      from django.urls import path, include
>
>      urlpatterns = [
>         path('admin/', admin.site.urls),
>         path('',include('myapp.urls')),
>      ]

__myapp/urls.py__
>      from django.urls import path
>      from . import views
>      app_name = 'myapp'
>      urlpatterns= [
>         path('',views.Post, name='index'),
>      ]

__myapp/views.py__
>      from django.shortcuts import render, get_object_or_404
>      from django.core.mail import send_mail
>      from django.conf import settings
>
>      def Post(request):
>         if request.method=='POST':
>            message=request.POST['message']
>           email=request.POST['email']
>           name=request.POST['name']
>           send_mail(
>                'Izox yozish',
>                 message,
>                ' settings.EMAIL_HOST_USER',
>                [email],
>                fail_silently=False
>               )
>          context={}
>          return render(request, 'post.html', context)
