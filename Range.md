### Rule Annotations

To validate a range, the annotation is:

``` java
@Range(errorMessage = R.string.rangeError, min = 10, max = 100, includeBounds = true)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation:
``` java
public class LoginViewModel extends BaseObservable {
    
    private int range;

    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateRange(range);
        // or
        validator.validateAll(range);
    }

    public String getRangeError() {
         return validator.getRangeErrorMessage();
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
            android:text="@={viewModel.range}"
            android:inputType="number"
            app:error="@{viewModel.rangeError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `rangeError`)
 - `min` (The minimum value the range value can be, defaults to `Integer.MIN_VALUE`)
 - `max` (The maximum value the range value can be, defaults to `Integer.MAX_VALUE`)
 - `includeBound` (If `true`, will allow the range value to equal `min` and `max`, defaults to `true`)
