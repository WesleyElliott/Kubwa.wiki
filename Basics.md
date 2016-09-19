### Dependancy

Firstly, to use the library, the dependancy is needed. Follow the steps [here](https://github.com/WesleyElliott/Kubwa#download) to add Kubwa to your project.

### Creating a ViewModel

This library was designed to be used with the MVVM pattern and Android's DataBinding library, so a ViewModel is needed:

``` java
public class LoginViewModel extends BaseObservable {
    // Our variables to bind to the UI
    private String email;
    private String password;

    public LoginViewModel() {

    }
}
```

### Setup the layout file

Following the Data Binding library, setup your layout resource file to include the ViewModel you created:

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
            android:text="@={viewModel.password}"
            android:inputType="textPassword"
            app:error="@{viewModel.passwordError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>

```

The `android:text` attributes are done as normal, binding to the ViewModel variables `email` and `password`.
Pay attention to the `app:error` attribute. We will create getter functions for this in a short while.

### Annotating the ViewMode

In order to generate the `LoginViewModelValidator`, we must annotate the class with rules:

``` java
@Email(errorMessage = R.string.emailError)
@Password(errorMessage = R.string.passwordError, scheme = PasswordRule.ALPHA_NUMERIC_SYMBOLS)
public class LoginViewModel extends BaseObservable {
    ...
}
```

### Using the ViewModelValidator

When you build the project, a Validator class will be generated based on the annotations of the class. The name is based on the ViewModel class's name, appended with `Validator`.

So, in our example `LoginViewModel` will generate a `LoginViewModelValidator` class. This needs to be instantiated with a `Context` (for string resource lookups):

``` java
@Email(errorMessage = R.string.emailError)
@Password(errorMessage = R.string.passwordError, scheme = PasswordRule.ALPHA_NUMERIC_SYMBOLS)
public class LoginViewModel extends BaseObservable {
    // Our variables to bind to the UI
    private String email;
    private String password;

    private LoginViewModelValidator validator;

    public LoginViewModel(Context context) {
        validator = new LoginViewModelValidator(context);
    }
}
```

### Validating and Errors

With the validator instantiated, we can validate our fields, either separately or all at once:

``` java
public class LoginViewModel extends BaseObservable {
    ...

    public View.OnClickListener onLoginClick() {
        return new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Separately
                validator.validateEmail(email);
                validator.validatePassword(password);

                // Or all at once
                validator.validateAll(email, password);

                if (validator.isValid()) {
                    //Do login call
                }
                notifyChange(); //NB
            }
        };
    }

    // Returns the error if invalid, or null if valid
    public String getEmailError() {
        return validator.getEmailErrorMessage();
    }

    // Returns the error if invalid, or null if valid
    public String getPasswordError() {
        return validator.getPasswordErrorMessage();
    }
}
```

It is important to note the `notifyChange()` - in order for the UI to update the errors, this needs to be called.

### Annotation Name Customisation

The `name` parameter for any rule annotation can be changed from the default value (`emailError`, `passwordError`, etc). Changing this changes the validator fields associated with it. For instance, `@Email(name="anotherName")` would mean the validate method would become `validator.validateAnotherName` and the error method would become `validator.getAnotherNameError()`

### Ending Off

And thats it - the ViewModelValidator is setup! Check the rest of the Wiki for the other types of rules.