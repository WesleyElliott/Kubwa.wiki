### Rule Annotations

Sometimes you may have a number of fields all requiring the same validation. Each rule annotation has the ability to have multiple validations, provided it follows the following pattern:

``` java
@NotNull.List({
    @NotNull(name = "streetError", errorMessage = R.string.streetError),
    @NotNull(name = "cityError", errorMessage = R.string.cityError),
    @NotNull(name = "countryError", errorMessage = R.string.countryError)
})
public class LoginViewModel extends BaseObservable {
    ....
}
```

Its _very_ important to name these annotations, as the build will fail with multiple methods having the same name if left to their defaults.

The validation:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String street;
    private String city;
    private String country;

    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateStreet(street);
        validator.validateCity(city);
        validator.validateCountry(country);
        // or
        validator.validateAll(street, city, country);
    }

    public String getStreetError() {
         return validator.getStreetErrorMessage();
    }

    public String getCityError() {
         return validator.getCityErrorMessage();
    }

    public String getCountryError() {
         return validator.getCountryErrorMessage();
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
            android:text="@={viewModel.street}"
            app:error="@{viewModel.streetError}"/>

        <EditText
            android:text="@={viewModel.city}"
            app:error="@{viewModel.cityError}"/>

        <EditText
            android:text="@={viewModel.country}"
            app:error="@{viewModel.countryError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```
