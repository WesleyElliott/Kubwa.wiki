### Rule Annotations

To validate a checkbox, the annotation is:

``` java
@Checked(errorMessage = R.string.checkedError)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation and an important method needed to update the `checked` variable is shown below:
``` java
public class LoginViewModel extends BaseObservable {
    
    private boolean checked;

    private LoginViewModelValidator validator;

    // NB - Needed to update the checked variable
    public void onCheckedChanged(View v) {
        checked = (((CheckBox) v).isChecked()));
    }

    public void validate() {
        validator.validateChecked(checked);
        // or
        validator.validateAll(checked);
    }

    public String getCheckedError() {
         return validator.getCheckedError();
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
        <CheckBox
            android:checked="@{viewModel.checked}"
            android:onClick="@{viewModel.onCheckedChanged}"
            app:error="@{viewModel.checkedError}"/>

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
 - `value` (Whether or not the checkbox should be checked or not to pass validation, defaults to `true`)
