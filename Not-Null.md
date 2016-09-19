### Rule Annotations

To validate a field that contains at the very least a character/digit, the annotation is:

``` java
@NotNull(errorMessage = R.string.notNullError)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String someValue;
    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateNotNull(someValue);
        // or
        validator.validateAll(someValue);
    }

    public String getNotNullError() {
         return validator.getNotNullErrorMessage();
    }
}
```

The layout would look like:

``` xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <data>
        <variable name="viewModel" type="com.project.LoginViewModel" />
    </data>
    <LinearLayout>
        <EditText
            android:text="@={viewModel.someValue}"
            app:error="@{viewModel.someValueError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `notNullError`)
