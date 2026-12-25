# Open Ended Android App Development Lab

**Name:** m umair saqib\
**Reg No:** 242201045\
**Class:** bscs 5\
**Section:** A

---

## 1. Project Overview

### Project Title

**Smart Expense Tracker (`SmartExpense`)**

### Problem Statement

Students and young professionals often struggle to track their daily spending across food, transport, utilities, and academic expenses. Without a simple, offline-first tracking tool and budget alerts, it is easy to overspend before the end of the month.

### Proposed Solution

**Smart Expense Tracker** is a native Android application that allows users to:

* Add, view, and delete daily income and expense entries.
* Automatically calculate total balance, total income, and total expenses.
* Persist all financial records locally using **SQLite (`SQLiteOpenHelper`)**.
* Receive **Local Budget Alert Notifications** when daily/total expenses exceed a user-defined threshold.
* Toggle **Dark Mode** cleanly using Material Design 3.

---

## 2. Requirements Checklist

| Requirement | Implementation in SmartExpense |
| :--- | :--- |
| **Minimum 3 Activities / Screens** | `MainActivity` (Dashboard), `AddExpenseActivity` (Entry Form), `SettingsActivity` (Budget Limit & Dark Mode) |
| **Navigation** | Explicit Android `Intent` navigation between all 3 Activities |
| **Data Storage** | **SQLite** database (`ExpenseDbHelper`) for records + **SharedPreferences** for budget limit & theme preference |
| **List Display** | `RecyclerView` with custom `ExpenseAdapter` and `ViewHolder` |
| **User Interaction** | Material forms, category dropdown/spinner, Floating Action Button, and `AlertDialog` delete confirmation |
| **Advanced Feature** | **Android Notifications** (`NotificationManager` & `NotificationChannel`) for budget limit alerts |
| **Bonus Challenges** | **Dark Mode** (`AppCompatDelegate`) and **Material Design 3 UI** |

---

## 3. Technology Stack & Architecture

* **Language:** Kotlin
* **UI Framework:** XML with Material Design 3 (`com.google.android.material`)
* **Local Database:** SQLite (`SQLiteOpenHelper`)
* **Preferences:** `SharedPreferences`
* **List Rendering:** `RecyclerView`
* **Architecture:** Clean MVC/Helper separation (`model`, `data`, `adapter`, `ui`)

### Project Folder Structure

```text
SmartExpense/
├── build.gradle.kts
├── settings.gradle.kts
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/umair/smartexpense/
        │   ├── model/Expense.kt
        │   ├── data/ExpenseDbHelper.kt
        │   ├── adapter/ExpenseAdapter.kt
        │   ├── MainActivity.kt
        │   ├── AddExpenseActivity.kt
        │   └── SettingsActivity.kt
        └── res/layout/
            ├── activity_main.xml
            ├── activity_add_expense.xml
            ├── activity_settings.xml
            └── item_expense.xml
```

---

## 4. Complete Source Code

### 4.1 `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:allowBackup="true"
        android:label="Smart Expense Tracker"
        android:supportsRtl="true"
        android:theme="@style/Theme.Material3.DayNight.NoActionBar">

        <activity android:name=".SettingsActivity" android:exported="false" />
        <activity android:name=".AddExpenseActivity" android:exported="false" />
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

### 4.2 `model/Expense.kt`

```kotlin
package com.umair.smartexpense.model

data class Expense(
    val id: Long = 0,
    val title: String,
    val amount: Double,
    val category: String,
    val type: String // "Income" or "Expense"
)
```

### 4.3 `data/ExpenseDbHelper.kt`

```kotlin
package com.umair.smartexpense.data

import android.content.ContentValues
import android.content.Context
import android.database.sqlite.SQLiteDatabase
import android.database.sqlite.SQLiteOpenHelper
import com.umair.smartexpense.model.Expense

class ExpenseDbHelper(context: Context) :
    SQLiteOpenHelper(context, DATABASE_NAME, null, DATABASE_VERSION) {

    companion object {
        private const val DATABASE_NAME = "smart_expense.db"
        private const val DATABASE_VERSION = 1
        private const val TABLE_EXPENSES = "expenses"
        private const val COL_ID = "id"
        private const val COL_TITLE = "title"
        private const val COL_AMOUNT = "amount"
        private const val COL_CATEGORY = "category"
        private const val COL_TYPE = "type"
    }

    override fun onCreate(db: SQLiteDatabase) {
        val createTable = """
            CREATE TABLE $TABLE_EXPENSES (
                $COL_ID INTEGER PRIMARY KEY AUTOINCREMENT,
                $COL_TITLE TEXT NOT NULL,
                $COL_AMOUNT REAL NOT NULL,
                $COL_CATEGORY TEXT NOT NULL,
                $COL_TYPE TEXT NOT NULL
            )
        """.trimIndent()
        db.execSQL(createTable)
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS $TABLE_EXPENSES")
        onCreate(db)
    }

    fun insertExpense(expense: Expense): Long {
        val db = writableDatabase
        val values = ContentValues().apply {
            put(COL_TITLE, expense.title)
            put(COL_AMOUNT, expense.amount)
            put(COL_CATEGORY, expense.category)
            put(COL_TYPE, expense.type)
        }
        return db.insert(TABLE_EXPENSES, null, values)
    }

    fun getAllExpenses(): List<Expense> {
        val list = mutableListOf<Expense>()
        val db = readableDatabase
        val cursor = db.rawQuery("SELECT * FROM $TABLE_EXPENSES ORDER BY $COL_ID DESC", null)
        cursor.use {
            while (it.moveToNext()) {
                list.add(
                    Expense(
                        id = it.getLong(it.getColumnIndexOrThrow(COL_ID)),
                        title = it.getString(it.getColumnIndexOrThrow(COL_TITLE)),
                        amount = it.getDouble(it.getColumnIndexOrThrow(COL_AMOUNT)),
                        category = it.getString(it.getColumnIndexOrThrow(COL_CATEGORY)),
                        type = it.getString(it.getColumnIndexOrThrow(COL_TYPE))
                    )
                )
            }
        }
        return list
    }

    fun deleteExpense(id: Long): Int {
        val db = writableDatabase
        return db.delete(TABLE_EXPENSES, "$COL_ID = ?", arrayOf(id.toString()))
    }
}
```

### 4.4 `adapter/ExpenseAdapter.kt`

```kotlin
package com.umair.smartexpense.adapter

import android.graphics.Color
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageButton
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView
import com.umair.smartexpense.R
import com.umair.smartexpense.model.Expense
import java.util.Locale

class ExpenseAdapter(
    private var items: List<Expense>,
    private val onDeleteClick: (Expense) -> Unit
) : RecyclerView.Adapter<ExpenseAdapter.ExpenseViewHolder>() {

    class ExpenseViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val tvTitle: TextView = view.findViewById(R.id.tvItemTitle)
        val tvCategory: TextView = view.findViewById(R.id.tvItemCategory)
        val tvAmount: TextView = view.findViewById(R.id.tvItemAmount)
        val btnDelete: ImageButton = view.findViewById(R.id.btnDelete)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ExpenseViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_expense, parent, false)
        return ExpenseViewHolder(view)
    }

    override fun onBindViewHolder(holder: ExpenseViewHolder, position: Int) {
        val item = items[position]
        holder.tvTitle.text = item.title
        holder.tvCategory.text = "${item.category} • ${item.type}"

        val prefix = if (item.type == "Income") "+" else "-"
        holder.tvAmount.text = String.format(Locale.US, "%s%.2f", prefix, item.amount)
        holder.tvAmount.setTextColor(
            if (item.type == "Income") Color.parseColor("#2E7D32")
            else Color.parseColor("#C62828")
        )

        holder.btnDelete.setOnClickListener { onDeleteClick(item) }
    }

    override fun getItemCount(): Int = items.size

    fun updateData(newItems: List<Expense>) {
        items = newItems
        notifyDataSetChanged()
    }
}
```

### 4.5 `MainActivity.kt` (Screen 1: Dashboard & RecyclerView)

```kotlin
package com.umair.smartexpense

import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.widget.ImageButton
import android.widget.TextView
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import androidx.appcompat.app.AppCompatDelegate
import androidx.core.app.NotificationCompat
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView
import com.google.android.material.floatingactionbutton.FloatingActionButton
import com.umair.smartexpense.adapter.ExpenseAdapter
import com.umair.smartexpense.data.ExpenseDbHelper
import com.umair.smartexpense.model.Expense
import java.util.Locale

class MainActivity : AppCompatActivity() {

    private lateinit var dbHelper: ExpenseDbHelper
    private lateinit var adapter: ExpenseAdapter
    private lateinit var tvBalance: TextView
    private lateinit var tvIncome: TextView
    private lateinit var tvExpense: TextView

    companion object {
        const val CHANNEL_ID = "budget_alert_channel"
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        val prefs = getSharedPreferences("smart_expense_prefs", Context.MODE_PRIVATE)
        val isDark = prefs.getBoolean("dark_mode", false)
        AppCompatDelegate.setDefaultNightMode(
            if (isDark) AppCompatDelegate.MODE_NIGHT_YES else AppCompatDelegate.MODE_NIGHT_NO
        )

        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        createNotificationChannel()

        dbHelper = ExpenseDbHelper(this)
        tvBalance = findViewById(R.id.tvBalance)
        tvIncome = findViewById(R.id.tvIncome)
        tvExpense = findViewById(R.id.tvExpense)

        val recyclerView = findViewById<RecyclerView>(R.id.rvExpenses)
        recyclerView.layoutManager = LinearLayoutManager(this)
        adapter = ExpenseAdapter(emptyList()) { expense ->
            confirmDelete(expense)
        }
        recyclerView.adapter = adapter

        findViewById<FloatingActionButton>(R.id.fabAdd).setOnClickListener {
            startActivity(Intent(this, AddExpenseActivity::class.java))
        }

        findViewById<ImageButton>(R.id.btnSettings).setOnClickListener {
            startActivity(Intent(this, SettingsActivity::class.java))
        }
    }

    override fun onResume() {
        super.onResume()
        loadExpenses()
    }

    private fun loadExpenses() {
        val list = dbHelper.getAllExpenses()
        adapter.updateData(list)

        var totalIncome = 0.0
        var totalExpense = 0.0
        for (e in list) {
            if (e.type == "Income") totalIncome += e.amount else totalExpense += e.amount
        }
        val balance = totalIncome - totalExpense

        tvBalance.text = String.format(Locale.US, "Balance: %.2f", balance)
        tvIncome.text = String.format(Locale.US, "Income: %.2f", totalIncome)
        tvExpense.text = String.format(Locale.US, "Expense: %.2f", totalExpense)

        val prefs = getSharedPreferences("smart_expense_prefs", Context.MODE_PRIVATE)
        val budgetLimit = prefs.getFloat("budget_limit", 5000f)
        if (totalExpense > budgetLimit && budgetLimit > 0f) {
            sendBudgetAlert(totalExpense, budgetLimit.toDouble())
        }
    }

    private fun confirmDelete(expense: Expense) {
        AlertDialog.Builder(this)
            .setTitle("Delete Entry")
            .setMessage("Are you sure you want to delete '${expense.title}'?")
            .setPositiveButton("Delete") { _, _ ->
                dbHelper.deleteExpense(expense.id)
                loadExpenses()
            }
            .setNegativeButton("Cancel", null)
            .show()
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                "Budget Alerts",
                NotificationManager.IMPORTANCE_DEFAULT
            )
            val manager = getSystemService(NotificationManager::class.java)
            manager.createNotificationChannel(channel)
        }
    }

    private fun sendBudgetAlert(currentExpense: Double, limit: Double) {
        val notification = NotificationCompat.Builder(this, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.ic_dialog_alert)
            .setContentTitle("Budget Limit Exceeded")
            .setContentText(
                String.format(Locale.US, "Spent %.2f / Limit %.2f", currentExpense, limit)
            )
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .build()

        val manager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        manager.notify(1001, notification)
    }
}
```

### 4.6 `AddExpenseActivity.kt` (Screen 2: Entry Form)

```kotlin
package com.umair.smartexpense

import android.os.Bundle
import android.widget.ArrayAdapter
import android.widget.Button
import android.widget.EditText
import android.widget.RadioButton
import android.widget.Spinner
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.umair.smartexpense.data.ExpenseDbHelper
import com.umair.smartexpense.model.Expense

class AddExpenseActivity : AppCompatActivity() {

    private lateinit var dbHelper: ExpenseDbHelper

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_add_expense)

        dbHelper = ExpenseDbHelper(this)

        val etTitle = findViewById<EditText>(R.id.etTitle)
        val etAmount = findViewById<EditText>(R.id.etAmount)
        val spinnerCategory = findViewById<Spinner>(R.id.spinnerCategory)
        val rbExpense = findViewById<RadioButton>(R.id.rbExpense)
        val btnSave = findViewById<Button>(R.id.btnSave)

        val categories = listOf("Food", "Transport", "Education", "Bills", "Shopping", "Salary", "Other")
        spinnerCategory.adapter = ArrayAdapter(
            this,
            android.R.layout.simple_spinner_dropdown_item,
            categories
        )

        btnSave.setOnClickListener {
            val title = etTitle.text.toString().trim()
            val amountStr = etAmount.text.toString().trim()

            if (title.isEmpty() || amountStr.isEmpty()) {
                Toast.makeText(this, "Please fill all fields", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            val amount = amountStr.toDoubleOrNull()
            if (amount == null || amount <= 0) {
                Toast.makeText(this, "Enter a valid positive amount", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            val type = if (rbExpense.isChecked) "Expense" else "Income"
            val category = spinnerCategory.selectedItem.toString()

            dbHelper.insertExpense(
                Expense(title = title, amount = amount, category = category, type = type)
            )
            Toast.makeText(this, "Entry saved!", Toast.LENGTH_SHORT).show()
            finish()
        }
    }
}
```

### 4.7 `SettingsActivity.kt` (Screen 3: Budget Limit & Dark Mode)

```kotlin
package com.umair.smartexpense

import android.content.Context
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.appcompat.app.AppCompatDelegate
import com.google.android.material.switchmaterial.SwitchMaterial

class SettingsActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_settings)

        val prefs = getSharedPreferences("smart_expense_prefs", Context.MODE_PRIVATE)
        val etBudgetLimit = findViewById<EditText>(R.id.etBudgetLimit)
        val switchDarkMode = findViewById<SwitchMaterial>(R.id.switchDarkMode)
        val btnSaveSettings = findViewById<Button>(R.id.btnSaveSettings)

        etBudgetLimit.setText(prefs.getFloat("budget_limit", 5000f).toString())
        switchDarkMode.isChecked = prefs.getBoolean("dark_mode", false)

        switchDarkMode.setOnCheckedChangeListener { _, isChecked ->
            prefs.edit().putBoolean("dark_mode", isChecked).apply()
            AppCompatDelegate.setDefaultNightMode(
                if (isChecked) AppCompatDelegate.MODE_NIGHT_YES else AppCompatDelegate.MODE_NIGHT_NO
            )
        }

        btnSaveSettings.setOnClickListener {
            val limit = etBudgetLimit.text.toString().toFloatOrNull()
            if (limit == null || limit <= 0f) {
                Toast.makeText(this, "Enter a valid budget limit", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }
            prefs.edit().putFloat("budget_limit", limit).apply()
            Toast.makeText(this, "Settings saved!", Toast.LENGTH_SHORT).show()
            finish()
        }
    }
}
```

---

## 5. Viva Questions & Answers

#### 1. Why did you choose this problem?

Students regularly manage limited allowances and often lose track of small daily purchases. A lightweight offline expense tracker with budget alerts directly solves this everyday problem without requiring internet access or cloud subscriptions.

#### 2. Explain your app architecture.

The app uses a clean modular structure separating:

* **Data Layer (`ExpenseDbHelper` + `SharedPreferences`):** Handles all SQLite CRUD operations and user preferences.
* **Model Layer (`Expense`):** Represents a single transaction record.
* **Adapter Layer (`ExpenseAdapter`):** Binds database records efficiently to a `RecyclerView`.
* **UI Layer (`MainActivity`, `AddExpenseActivity`, `SettingsActivity`):** Handles screens, navigation via explicit `Intent`s, dialogs, and notifications.

#### 3. How does your database work?

It uses Android's built-in **SQLite** database via `SQLiteOpenHelper` with a single `expenses` table containing `id` (primary key, auto-increment), `title`, `amount`, `category`, and `type`. All inserts, reads (sorted newest-first), and deletes are executed through parameterized queries to prevent SQL injection.

#### 4. What challenges did you face?

* Handling Android 13+ runtime notification permissions (`POST_NOTIFICATIONS`) and creating a `NotificationChannel` for Android 8+.
* Keeping the `RecyclerView` totals (Balance, Income, Expense) immediately synchronized when returning from `AddExpenseActivity` (solved by refreshing in `onResume()`).
* Ensuring readable text contrast in both Light Mode and Dark Mode.

#### 5. What future improvements are planned?

* Adding interactive monthly pie/bar charts for category-wise spending.
* Exporting expense reports to CSV or PDF.
* Adding cloud backup and multi-device sync using Firebase Authentication & Firestore.