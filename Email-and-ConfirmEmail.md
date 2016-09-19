### Rule Annotations

To validate an email (and a confirm email), the annotations are:

``` java
@Email(errorMessage = R.string.emailError)
@ConfirmEmail(errorMessage = R.string.confirmEmailError)
public class LoginViewModel extends BaseObservable {
    ....
}
```
which are validated like:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String email;
    private String confirmEmail;

    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateEmail(email);
        validator.validateConfirmEmail(confirmEmail);
        // or
        validator.validateAll(email, confirmEmail);
    }

    public String getEmailError() {
         return validator.getEmailErrorMessage();
    }

    public String getConfirmEmailError() {
         return validator.getConfirmEmailErrorMessage();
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
            android:text="@={viewModel.email}"
            android:inputType="textEmailAddress"
            app:error="@{viewModel.emailError}"/>

        <EditText
            android:text="@={viewModel.confirmEmail}"
            android:inputType="textEmailAddress"
            app:error="@{viewModel.confirmEmailError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `emailError` and `confirmEmailError`)
