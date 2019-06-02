Read the [allauth docs](https://django-allauth.readthedocs.io/en/latest/installation.html) for basic installation.

## Django Default Settings

```python3
LOGIN_REDIRECT_URL = '/'
ACCOUNT_LOGOUT_REDIRECT_URL = '/'
```

```python3
AUTHENTICATION_BACKENDS = (
    "django.contrib.auth.backends.ModelBackend",
    "allauth.account.auth_backends.AuthenticationBackend",
    'social_core.backends.google.GoogleOAuth2', # Google
    'social_core.backends.facebook.FacebookOAuth2', # Facebook
)
```

```python3

## Required

Honestly, I still don't know why.

```
SITE_ID = 1
```

## Enable Email
```python3
ACCOUNT_EMAIL_REQUIRED = True
ACCOUNT_AUTHENTICATION_METHOD = 'email'
ACCOUNT_USERNAME_REQUIRED = False
ACCOUNT_UNIQUE_EMAIL = True
ACCOUNT_EMAIL_VERIFICATION = 'none'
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

## Urls & Views

```python3
from allauth.account.views import LoginView, LogoutView, SignupView

urlpatterns = [
    path('account/login', LoginView.as_view(template_name='login.html'), name='account_login'),
    path('account/signup', SignupView.as_view(template_name='signup.html'), name='account_signup'),
    path('account/logout', LogoutView.as_view(), name='account_logout'),

    re_path(r'^account/login/$', views.login, name='account_login'),
    re_path(r'^account/signup/$', views.signup, name='account_signup'),
]
```

## Default URLs

```python3
urlpatterns = [
    re_path(r'^account/', include('allauth.urls')),
]
```

Use `{{ form }}` variable within template.

### Bootstrap Login Template

```html
<form method="post">
  {% csrf_token %}
  <div class="form-group">
    <label for="id_login">{% trans 'Email' %}</label>
    <input class="form-control" type="email" name="login" autofocus="" required="" id="id_login">
    <div class="invalid">
      {{ form.login.errors.as_text }}
    </div>
  </div>
  <div class="form-group">
    <label for="id_password1">{% trans 'Password' %}</label>
    <input class="form-control" type="password" name="password" required="" id="id_password">
    <div class="invalid">
      {{ form.password.errors.as_text }}
    </div>
  </div>
  <div class="invalid">
    {{ form.non_field_errors.as_text }}
  </div>
  <a href="{% url 'account_signup' %}?next={{ request.GET.next }}">{% trans 'Sign Up' %}</a>
  <button type="submit" class="btn">{% trans 'Sign In' %}</button>
</form>
```

### Bootstrap Signup Template
```html
<form method="post">
  {% csrf_token %}
  <div class="form-group">
    <label for="id_email">{% trans 'Email' %}</label>
    <input class="form-control" type="email" name="email" autofocus="" required="" id="id_email">
    <div class="invalid">
      {{ form.email.errors.as_text }}
    </div>
  </div>
  <div class="form-group">
    <label for="id_password1">{% trans 'Password' %}</label>
    <input class="form-control" type="password" name="password1" required="" id="id_password1">
    <div class="invalid">
      {{ form.password1.errors.as_text }}
    </div>
  </div>
  <div class="invalid">
    {{ form.non_field_errors.as_text }}
  </div>
  <button type="submit" class="btn">{% trans 'Sign Up' %}</button>
</form>
```


## Social Login Requisites

```python3
SOCIAL_AUTH_FACEBOOK_KEY = FACEBOOK_KEY
SOCIAL_AUTH_FACEBOOK_SECRET = FACEBOOK_SECRET
SOCIAL_AUTH_FACEBOOK_SCOPE = ['email']
SOCIAL_AUTH_FACEBOOK_PROFILE_EXTRA_PARAMS = {
  'fields': 'id, name, email'
}
```

```python3
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY = GOOGLE_KEY
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = GOOGLE_SECRET
SOCIAL_AUTH_GOOGLE_OAUTH2_SCOPE = ['email']
```