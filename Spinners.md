### Rule Annotations

To validate a spinner value, the annotation is:

``` java
@Select(errorMessage = R.string.spinnerError, value = 0)
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation an an important method needed to update the `spinnerIndex` are shown below:
``` java
public class LoginViewModel extends BaseObservable {
    
    private int spinnerIndex;
    private LoginViewModelValidator validator;

    // NB - needed to update the spinnerIndex
    public Spinner.OnItemSelectedListener onSelectionChanged() {
        return new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> adapterView, View view, int i, long l) {
                spinnerIndex = i;
            }

            @Override
            public void onNothingSelected(AdapterView<?> adapterView) {

            }
        };
    }

    public void validate() {
        validator.validateSpinner(spinnerIndex);
        // or
        validator.validateAll(spinnerIndex);
    }

    public String getSpinnerError() {
         return validator.getSpinnerErrorMessage();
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
        <Spinner
            app:spinnerError="@{viewModel.spinnerError}"
            app:selectionChange="@{viewModel.onSelectionChanged}" />

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `spinnerError`)
 - `value` (The value of the minimum index spinner, defaults to -1. Ie, if any selection is required, leave as -1. If the first item is a hint, then the user needs to select something greater than 0, so `value` should be set to 0)
