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
         return validator.getEmailError();
    }

    public String getConfirmEmailError() {
         return validator.getConfirmEmailError();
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

### Customisation

As with all rule annotations, certain parts can be customised. Although `errorMessage` is required, you have the option to change the `name` from the default (`emailError` and `confirmEmailError`). Changing this changes the validator fields associated with it. For instance, `@Email(name="anotherName")` would mean the validate method would become `validator.validateAnotherName` and the error method would become `validator.getAnotherNameError()`