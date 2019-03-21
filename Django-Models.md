# Model Fields

## Boolean Field
```
models.BooleanField(default=False)
```

## IntegerField
```
models.IntegerField(default=0)
```

## CharField
```
models.CharField(max_length=200, null=True, blank=False)
```

## TextField
```
models.TextField(max_length=1024, null=True, blank=False)
```

## DateTimeField
```
date_created = models.DateTimeField(verbose_name='', name='', default=timezone.now, editable=False, null=True, blank=False)
```

## ForeignKey
```
models.ForeignKey(Model, related_name='models', on_delete=models.CASCADE, null=True)
```

## OneToOneField
```
from django.contrib.auth import get_user_model
models.OneToOneField(get_user_model(), on_delete=models.PROTECT, null=True)
```
```
# choices
models.DELETE  # delete related
models.PROTECT  # error on delete
models.NULL  # nullify on delete
```

## Char Validators
```
# consider using SlugField
from django.core.validators import validate_slug
name = models.CharField(max_length=255, validators=[validate_slug])

from django.contrib.auth.validators import UnicodeUsernameValidator
name = models.CharField(max_length=255, validators=[UnicodeUsernameValidator])
```

## Choices
```
FRESHMAN = 'FR'
SOPHOMORE = 'SO'
JUNIOR = 'JR'
SENIOR = 'SR'
YEAR_IN_SCHOOL_CHOICES = (
    (FRESHMAN, 'Freshman'),
    (SOPHOMORE, 'Sophomore'),
    (JUNIOR, 'Junior'),
    (SENIOR, 'Senior'),
)
year_in_school = models.CharField(
    max_length=2,
    choices=YEAR_IN_SCHOOL_CHOICES,
    default=FRESHMAN,
)
```

## UUIDField
```
import uuid
id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
```

## Misc
[BigAutoField](https://docs.djangoproject.com/en/2.1/ref/models/fields/#bigautofield)
[SlugField](https://docs.djangoproject.com/en/2.1/ref/models/fields/#slugfield)