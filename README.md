# Ex.No:1 To create a HelloWorld Activity using all lifecycles methods to display messages.

## AIM:

To create a HelloWorld Activity using all lifecycles methods to display messages using Android Studio.

## EQUIPMENTS REQUIRED:

Latest Version Android Studio

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as HelloWorld and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display message give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the text “Hello World”.
Developed by: Mohammed Ghufran P
Registeration Number : 212225230178
*/
```
### activity_main.xml:
```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Android Life Cycle"
        app:layout_constraintBottom_toTopOf="@+id/textView2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.417"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="332dp"
        android:text="Welcome to Android Studio"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.452"
        app:layout_constraintStart_toStartOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
### Main Activity.java:
```
package com.example.exp11;

import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Toast t= Toast.makeText(getApplicationContext(),"OnCreate Successfull",Toast.LENGTH_LONG);
        t.show();
    }
    @Override
    protected void onStart(){
        super.onStart();
        Toast t=Toast.makeText(getApplicationContext(),"OnStart Successfull",Toast.LENGTH_LONG);
        t.show();
    }

    @Override
    protected void onResume(){
        super.onResume();
        Toast t=Toast.makeText(getApplicationContext(),"OnResume Successfull",Toast.LENGTH_LONG);
        t.show();
    }

    @Override
    protected void onPause(){
        super.onPause();
        Toast t=Toast.makeText(getApplicationContext(),"OnPause Successfull",Toast.LENGTH_LONG);
        t.show();
    }

    @Override
    protected void onStop(){
        super.onStop();
        Toast t=Toast.makeText(MainActivity.this,"OnStop Successfull",Toast.LENGTH_LONG);
        t.show();
    }

    @Override
    protected void onRestart(){
        super.onRestart();
        Toast t=Toast.makeText(MainActivity.this,"OnRestart Successfull",Toast.LENGTH_LONG);
        t.show();
    }
    @Override
    protected void onDestroy(){
        super.onDestroy();
        Toast t=Toast.makeText(MainActivity.this,"OnDestroy Successfull",Toast.LENGTH_LONG);
        t.show();
    }
}
```
## OUTPUT
<img width="578" height="1280" alt="906bd550-b3a0-47eb-bbb5-5513fa9ba1fe" src="https://github.com/user-attachments/assets/0335406e-9797-45d1-8902-8ad040bf6302" />
<img width="578" height="1280" alt="923c0a1a-fb80-4c81-b571-2ba0a1ac7a79" src="https://github.com/user-attachments/assets/a747b57b-fd25-43de-930e-b0f072e49062" />
<img width="578" height="1280" alt="21a87733-eefc-4057-ac5b-9146bb2e4afd" src="https://github.com/user-attachments/assets/24154ea6-9095-4057-9cf7-e9a8859b9740" />
<img width="578" height="1280" alt="ac90b0cd-1de9-4fab-98dc-0bbff89f6274" src="https://github.com/user-attachments/assets/8a7ff00e-f4ff-4f9d-87d9-caf0270e1c48" />
<img width="578" height="1280" alt="bb428648-4d10-49ca-bb75-1061ee047606" src="https://github.com/user-attachments/assets/30c1ab50-ea1d-48ab-82ed-a6eed1c18e51" />

## RESULT
Thus a Simple Android Application create a HelloWorld Activity using all lifecycles methods to display messages using Android Studio is developed and executed successfully.
