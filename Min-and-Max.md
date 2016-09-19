### Rule Annotations

To validate min and max values, the annotations are:

``` java
@Min(errorMessage = R.string.minError, value = 10)
@Max(errorMessage = R.string.maxError, value = 50)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation and an important method needed to update the `checked` variable is shown below:
``` java
public class LoginViewModel extends BaseObservable {
    
    private int min;
    private int max;

    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateMin(min);
        validator.validateMax(max);
        // or
        validator.validateAll(min, max);
    }

    public String getMinError() {
         return validator.getMinError();
    }

    public String getMaxError() {
         return validator.getMaxError();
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
            android:text="@={viewModel.min}"
            android:inputType="number"
            app:error="@{viewModel.minError}"/>

        <EditText
            android:text="@={viewModel.max}"
            android:inputType="number"
            app:error="@{viewModel.maxError}"/>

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
 - `value` (The value to validate against - `min` greater than `value`, `max` less than `value`, defaults to 0, for both `min` and `max`)
