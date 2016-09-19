### Rule Annotations

To validate a mobile number with the format: +0001234567890 (+000 can be one, two or three digits. The rest is 10 digits), the annotation is:

``` java
@MobileNumber(errorMessage = R.string.mobileNumberError)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String mobileNumber;
    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateMobileNumber(mobileNumber);
        // or
        validator.validateAll(mobileNumber);
    }

    public String getMobileNumberError() {
         return validator.getMobileNumberErrorMessage();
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
            android:text="@={viewModel.mobileNumber}"
            app:error="@{viewModel.mobileNumberError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `mobileNumberError`)
