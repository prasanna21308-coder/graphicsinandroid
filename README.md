
# Ex.No: 07 Design an application that draws basic graphical primitives on the screen.


## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to create and design an android application that draws basic graphical primitives on the screen.
Developed by: PRASANNA V
Registeration Number : 212225220072
*/
```
## mainactivity.java
```
package com.example.graphicalprimitives;

import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.Path;
import android.graphics.RectF;
import android.os.Bundle;
import android.widget.ImageView;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        setupGraphicalPrimitives();
    }

    private void setupGraphicalPrimitives() {
        int width = 300;
        int height = 300;

        Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);

        // 1. ImageView 1: Rectangle Primitive
        Bitmap bmp1 = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888);
        Canvas canvas1 = new Canvas(bmp1);
        canvas1.drawColor(Color.parseColor("#F0F4F8"));
        paint.setColor(Color.RED);
        paint.setStyle(Paint.Style.FILL);
        canvas1.drawRect(50, 50, 250, 250, paint);
        ((ImageView) findViewById(R.id.imageView)).setImageBitmap(bmp1);

        // 2. ImageView 2: Circle Primitive
        Bitmap bmp2 = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888);
        Canvas canvas2 = new Canvas(bmp2);
        canvas2.drawColor(Color.parseColor("#F0F4F8"));
        paint.setColor(Color.GREEN);
        paint.setStyle(Paint.Style.FILL);
        canvas2.drawCircle(150, 150, 90, paint);
        ((ImageView) findViewById(R.id.imageView2)).setImageBitmap(bmp2);

        // 3. ImageView 3: Line & Arc Primitives
        Bitmap bmp3 = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888);
        Canvas canvas3 = new Canvas(bmp3);
        canvas3.drawColor(Color.parseColor("#F0F4F8"));
        paint.setColor(Color.BLUE);
        paint.setStrokeWidth(12f);
        paint.setStyle(Paint.Style.STROKE);
        canvas3.drawLine(40, 40, 260, 260, paint);
        paint.setColor(Color.rgb(255, 140, 0)); // Dark Orange
        paint.setStyle(Paint.Style.FILL);
        RectF arcRect = new RectF(60, 60, 240, 240);
        canvas3.drawArc(arcRect, 0, 270, true, paint);
        ((ImageView) findViewById(R.id.imageView3)).setImageBitmap(bmp3);

        // 4. ImageView 4: Path / Polygon (Triangle) Primitive
        Bitmap bmp4 = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888);
        Canvas canvas4 = new Canvas(bmp4);
        canvas4.drawColor(Color.parseColor("#F0F4F8"));
        paint.setColor(Color.MAGENTA);
        paint.setStyle(Paint.Style.FILL);
        Path path = new Path();
        path.moveTo(150, 40);
        path.lineTo(40, 260);
        path.lineTo(260, 260);
        path.close();
        canvas4.drawPath(path, paint);
        ((ImageView) findViewById(R.id.imageView4)).setImageBitmap(bmp4);
    }
}

```
## activity_main.xml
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
        android:id="@+id/titleTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="32dp"
        android:text="@string/title_graphical_primitives"
        android:textSize="22sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="140dp"
        android:layout_height="140dp"
        android:contentDescription="@string/desc_shape_one"
        app:layout_constraintBottom_toTopOf="@+id/imageView3"
        app:layout_constraintEnd_toStartOf="@+id/imageView2"
        app:layout_constraintHorizontal_chainStyle="packed"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/titleTextView"
        tools:srcCompat="@tools:sample/avatars" />

    <ImageView
        android:id="@+id/imageView2"
        android:layout_width="140dp"
        android:layout_height="140dp"
        android:contentDescription="@string/desc_shape_two"
        app:layout_constraintBottom_toTopOf="@+id/imageView4"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toBottomOf="@+id/titleTextView"
        tools:srcCompat="@tools:sample/backgrounds/scenic" />

    <ImageView
        android:id="@+id/imageView3"
        android:layout_width="140dp"
        android:layout_height="140dp"
        android:contentDescription="@string/desc_shape_three"
        app:layout_constraintBottom_toTopOf="@+id/imageView4"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@+id/imageView4"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/imageView"
        tools:srcCompat="@tools:sample/backgrounds/scenic" />

    <ImageView
        android:id="@+id/imageView4"
        android:layout_width="140dp"
        android:layout_height="140dp"
        android:contentDescription="@string/desc_shape_four"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/imageView3"
        app:layout_constraintTop_toBottomOf="@+id/imageView2"
        tools:srcCompat="@tools:sample/avatars" />

</androidx.constraintlayout.widget.ConstraintLayout>

```

## OUTPUT

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/333d1a85-b671-444d-af1f-a4264a08b9ce" />

<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/4ebb1415-e0f8-40e9-8aa7-67ba8662cad1" />




## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
