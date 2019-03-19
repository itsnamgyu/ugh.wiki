# Django - allauth Setup

Read the [allauth docs](https://django-allauth.readthedocs.io/en/latest/installation.html) for basic installation.

## Enable Email
```python3
ACCOUNT_EMAIL_REQUIRED = True
ACCOUNT_AUTHENTICATION_METHOD = 'email'
ACCOUNT_USERNAME_REQUIRED = False
ACCOUNT_UNIQUE_EMAIL = True
```

## Etc
```python3
ACCOUNT_SIGNUP_PASSWORD_ENTER_TWICE = False
ACCOUNT_SESSION_REMEMBER = True
ACCOUNT_LOGOUT_ON_GET = True
```

## Email Verification (via Gmail)
```python3
ACCOUNT_EMAIL_VERIFICATION = 'none'
EMAIL_USE_TLS = True
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = ''
EMAIL_HOST_PASSWORD = ''
EMAIL_PORT = 587
```

## Views
```python3
from allauth.account.views import LoginView, LogoutView, SignupView

path('login', LoginView.as_view(template_name='login.html'), name='account_login'),
path('signup', SignupView.as_view(template_name='signup.html'), name='account_signup'),
path('logout', LogoutView.as_view(), name='account_logout'),
```