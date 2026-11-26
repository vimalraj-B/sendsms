# Ex.No:3 Design an android application Send SMS using Intent.
### Developed By : VIMALRAJ B
### Register Number : 212224230304

## AIM:

To create and design an android application Send SMS using Intent using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as smsintent and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Send SMS and Display details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:

### MainActivity.java
```java
package com.example.exp_03;

import android.os.Bundle;
import android.content.Intent;
import android.net.Uri;
import android.widget.EditText;
import android.widget.Button;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    EditText phoneBox, messageBox;
    Button sendBtn;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        phoneBox = findViewById(R.id.etNumber);
        messageBox = findViewById(R.id.etMessage);
        sendBtn = findViewById(R.id.btnSend);
        sendBtn.setOnClickListener(v -> {
            String phoneNo = phoneBox.getText().toString();
            String message = messageBox.getText().toString();
            Uri uri = Uri.parse("smsto:" + phoneNo);
            Intent intent = new Intent(Intent.ACTION_SENDTO, uri);
            intent.putExtra("sms_body", message);
            startActivity(intent);
        });
    }
}
```
### activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="25dp"
    android:background="#F2F5FF">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="SMS APPLICATION"
        android:textSize="26sp"
        android:textStyle="bold"
        android:textColor="#303F9F"
        android:layout_marginBottom="35dp"/>

    <EditText
        android:id="@+id/etNumber"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Mobile Number"
        android:inputType="phone"
        android:padding="15dp"
        android:backgroundTint="#303F9F"/>

    <EditText
        android:id="@+id/etMessage"
        android:layout_width="match_parent"
        android:layout_height="130dp"
        android:hint="Enter Your Message"
        android:inputType="textMultiLine"
        android:gravity="top"
        android:padding="15dp"
        android:layout_marginTop="20dp"
        android:backgroundTint="#303F9F"/>

    <Button
        android:id="@+id/btnSend"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="SEND SMS"
        android:textSize="18sp"
        android:textStyle="bold"
        android:backgroundTint="#303F9F"
        android:textColor="#FFFFFF"
        android:layout_marginTop="30dp"/>

</LinearLayout>
```
## OUTPUT

<img width="1776" height="1022" alt="Screenshot 2026-11-26 221230" src="https://github.com/user-attachments/assets/8868fc94-481a-41c7-b1a1-e10031a7e4bf" />



<img width="1770" height="1017" alt="Screenshot 2026-11-26 221250" src="https://github.com/user-attachments/assets/cd653620-8c6b-4ec6-bbb3-b76dd9ec7eb0" />




<img width="448" height="897" alt="Screenshot 2026-11-26 221359" src="https://github.com/user-attachments/assets/bc8555e6-2654-4262-94be-5f2761b63bc6" />


<img width="432" height="897" alt="Screenshot 2026-11-26 221439" src="https://github.com/user-attachments/assets/479381e2-3a94-45af-ad08-645746c1c87a" />



## RESULT
Thus a Simple Android Application create and design an android application Send SMS using Intent using Android Studio is developed and executed successfully.
