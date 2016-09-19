### Rule Annotations

To validate a credit card value, the annotation is:

``` java
@CreditCard(errorMessage = R.string.creditCardError, types = {CreditCardRule.Type.MASTERCARD})
public class LoginViewModel extends BaseObservable {
    ....
}
```
The validation:
``` java
public class LoginViewModel extends BaseObservable {
    
    private String creditCard;
    private LoginViewModelValidator validator;

    public void validate() {
        validator.validateCreditCard(creditCard);
        // or
        validator.validateAll(creditCard);
    }

    public String getCreditCardError() {
         return validator.getCreditCardErrorMessage();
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
            android:text="@={viewModel.creditCard}"
            android:inputType="numberSigned"
            app:error="@{viewModel.creditCardError}"/>

        <Button
            android:onClick="@{viewModel.onLoginClick()}"/>
    </LinearLayout>
</layout>
```

### Annotation Options

Required:
 - `errorMessage` (String resource of the error to display)

Optional:
 - `name` (Name associated with the field, defaults to `creditCardError`)
 - `types` (A list of credit card types to be validated, defaults to `{CreditCardRule.Type.VISA, CreditCardRule.Type.MASTERCARD}`

### Credit Card Types

The following credit card types are currently supported:
 - `CreditCardRule.Type.VISA`
 - `CreditCardRule.Type.MASTERCARD`
