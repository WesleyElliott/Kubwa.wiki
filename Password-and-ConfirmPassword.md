### Rule Annotations

To validate a password (and a confirm password), the annotations are:

``` java
@Password(errorMessage = R.string.passwordError)
@ConfirmPassword(errorMessage = R.string.confirmPasswordError)
public class LoginViewModel extends BaseObservable {
    ....
}
```
which are validated like:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String password;
    private String confirmPassword;

    private LoginViewModelValidator validator;

    public void validate() {
        validator.validatePassword(password);
        validator.validateConfirmPassword(confirmPassword);
        // or
        validator.validateAll(password, confirmPassword);
    }

    public String getPasswordError() {
         return validator.getPasswordErrorMessage();
    }

    public String getConfirmPasswordError() {
         return validator.getConfirmPasswordErrorMessage();
    }
}
```

The layout would look like the example in [Basics](https://github.com/WesleyElliott/Kubwa/wiki/Basics):

``` xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <data>
        <variable name="viewModel" type="com.project.LoginViewModel" />
    </data>
    <LinearLayout>
        <EditText
            android:text="@={viewModel.password}"
            app:error="@{viewModel.passwordError}"/>

        <EditText
            android:text="@={viewModel.confirmPassword}"
            app:error="@{viewModel.confirmPasswordError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `passwordError` and `confirmPasswordError`)
 - `scheme` (The type of password validation, defaults to `Scheme.ANY`)

### Password Scheme's

 - ANY
 - ALPHA
 - ALPHA_MIXED_CASE
 - NUMERIC
 - ALPHA_NUMERIC
 - ALPHA_NUMERIC_MIXED_CASE
 - ALPHA_NUMERIC_SYMBOLS
 - ALPHA_NUMERIC_MIXED_CASE_SYMBOLS