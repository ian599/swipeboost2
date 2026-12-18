name: Build APK
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Write project files
        run: |
          mkdir -p app/src/main/java/app/swipeboost app/src/main/res/xml app/src/main/res/values app/src/main/res/drawable

          cat > settings.gradle.kts <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "SwipeBoost"
          include(":app")
          EOF

          cat > build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          EOF

          cat > app/build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }
          android {
              namespace = "app.swipeboost"
              compileSdk = 34
              defaultConfig {
                  applicationId = "app.swipeboost"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 2
                  versionName = "2.0"
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:label="@string/app_name"
                  android:theme="@android:style/Theme.DeviceDefault.Light.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
                  <service
                      android:name=".BoostService"
                      android:exported="true"
                      android:label="@string/app_name"
                      android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
                      <intent-filter>
                          <action android:name="android.accessibilityservice.AccessibilityService" />
                      </intent-filter>
                      <meta-data
                          android:name="android.accessibilityservice"
                          android:resource="@xml/swipe_service" />
                  </service>
                  <service
                      android:name=".ToggleTile"
                      android:exported="true"
                      android:icon="@drawable/ic_tile"
                      android:label="@string/tile_name"
                      android:permission="android.permission.BIND_QUICK_SETTINGS_TILE">
                      <intent-filter>
                          <action android:name="android.service.quicksettings.action.QS_TILE" />
                      </intent-filter>
                  </service>
              </application>
          </manifest>
          EOF

          cat > app/src/main/res/xml/swipe_service.xml <<'EOF'
          <accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
              android:accessibilityFeedbackType="feedbackGeneric"
              android:canPerformGestures="true"
              android:description="@string/svc_desc" />
          EOF

          cat > app/src/main/res/values/strings.xml <<'EOF'
          <resources>
              <string name="app_name">滑動放大器</string>
              <string name="tile_name">滑動放大</string>
              <string name="svc_desc">在範圍內輕輕一滑，就會送出放大的滑動；點一下和長按會轉給下面的 App。不會讀取畫面內容。</string>
          </resources>
          EOF

          cat > app/src/main/res/drawable/ic_tile.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="24dp"
              android:height="24dp"
              android:viewportWidth="24"
              android:viewportHeight="24">
              <path
                  android:fillColor="#FFFFFFFF"
                  android:pathData="M12,4l-6,6h4v10h4V10h4z" />
          </vector>
          EOF

          cat > app/src/main/java/app/swipeboost/ToggleTile.kt <<'EOF'
          package app.swipeboost

          import android.service.quicksettings.Tile
          import android.service.quicksettings.TileService

          class ToggleTile : TileService() {
              override fun onStartListening() {
                  refresh()
              }

              override fun onClick() {
                  val sp = getSharedPreferences("cfg", MODE_PRIVATE)
                  sp.edit().putBoolean("on", !sp.getBoolean("on", true)).apply()
                  refresh()
              }

              private fun refresh() {
                  val on = getSharedPreferences("cfg", MODE_PRIVATE).getBoolean("on", true)
                  val t = qsTile ?: return
                  t.state = if (on) Tile.STATE_ACTIVE else Tile.STATE_INACTIVE
                  t.updateTile()
              }
          }
          EOF

          cat > app/src/main/java/app/swipeboost/BoostService.kt <<'EOF'
          package app.swipeboost

          import android.accessibilityservice.AccessibilityService
          import android.accessibilityservice.GestureDescription
          import android.content.Intent
          import android.content.SharedPreferences
          import android.graphics.Color
          import android.graphics.Path
          import android.graphics.PixelFormat
          import android.view.Gravity
          import android.view.MotionEvent
          import android.view.View
          import android.view.WindowManager
          import android.view.accessibility.AccessibilityEvent
          import kotlin.math.abs
          import kotlin.math.min

          class BoostService : AccessibilityService() {
              private lateinit var wm: WindowManager
              private lateinit var sp: SharedPreferences
              private var strip: View? = null
              private val listener = SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
                  if (key != "gain") addStrip()
              }

              override fun onServiceConnected() {
                  wm = getSystemService(WINDOW_SERVICE) as WindowManager
                  sp = getSharedPreferences("cfg", MODE_PRIVATE)
                  sp.registerOnSharedPreferenceChangeListener(listener)
                  addStrip()
              }

              override fun onAccessibilityEvent(event: AccessibilityEvent?) {}
              override fun onInterrupt() {}

              override fun onUnbind(intent: Intent?): Boolean {
                  if (::sp.isInitialized) sp.unregisterOnSharedPreferenceChangeListener(listener)
                  removeStrip()
                  return super.onUnbind(intent)
              }

              private fun removeStrip() {
                  strip?.let { runCatching { wm.removeView(it) } }
                  strip = null
              }

              private fun addStrip() {
                  removeStrip()
                  if (!sp.getBoolean("on", true)) return
                  val dm = resources.displayMetrics
                  val wp = sp.getInt("wp", 40)
                  val hp = sp.getInt("hp", 70)
                  val v = View(this)
                  v.setBackgroundColor(
                      if (sp.getBoolean("show", false)) Color.argb(60, 47, 91, 255) else Color.TRANSPARENT
                  )
                  var x0 = 0f
                  var y0 = 0f
                  var t0 = 0L
                  var multi = false
                  v.setOnTouchListener { _, e ->
                      when (e.actionMasked) {
                          MotionEvent.ACTION_DOWN -> { x0 = e.rawX; y0 = e.rawY; t0 = e.eventTime; multi = false }
                          MotionEvent.ACTION_POINTER_DOWN -> multi = true
                          MotionEvent.ACTION_UP -> if (!multi) release(x0, y0, e.rawX, e.rawY, e.eventTime - t0)
                      }
                      true
                  }
                  val w = if (wp >= 100) WindowManager.LayoutParams.MATCH_PARENT else (dm.widthPixels * wp / 100f).toInt()
                  val h = if (hp >= 100) WindowManager.LayoutParams.MATCH_PARENT else (dm.heightPixels * hp / 100f).toInt()
                  val lp = WindowManager.LayoutParams(
                      w, h,
                      WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY,
                      WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL,
                      PixelFormat.TRANSLUCENT
                  )
                  lp.gravity = (if (sp.getBoolean("left", false)) Gravity.START else Gravity.END) or Gravity.CENTER_VERTICAL
                  wm.addView(v, lp)
                  strip = v
              }

              private fun send(path: Path, dur: Long) {
                  dispatchGesture(
                      GestureDescription.Builder()
                          .addStroke(GestureDescription.StrokeDescription(path, 0L, dur))
                          .build(),
                      null, null
                  )
              }

              private fun release(x0: Float, y0: Float, x1: Float, y1: Float, ms: Long) {
                  val slop = 10 * resources.displayMetrics.density
                  val dx = x1 - x0
                  val dy = y0 - y1
                  when {
                      abs(dx) < slop && abs(dy) < slop -> {
                          val p = Path()
                          p.moveTo(x1, y1)
                          send(p, if (ms > 350) 700L else 50L)
                      }
                      abs(dy) >= abs(dx) -> boost(x0, y0, dy, ms)
                      else -> {
                          val p = Path()
                          p.moveTo(x0, y0)
                          p.lineTo(x1, y1)
                          send(p, ms.coerceIn(30L, 400L))
                      }
                  }
              }

              private fun boost(x: Float, y: Float, dy: Float, ms: Long) {
                  val dm = resources.displayMetrics
                  val gain = sp.getInt("gain", 8)
                  val h = dm.heightPixels.toFloat()
                  val dist = min(abs(dy) * gain, h * 0.7f)
                  val sign = if (dy > 0) 1f else -1f
                  val m = 24 * dm.density
                  val cy = y.coerceIn(dist / 2 + m, h - dist / 2 - m)
                  val path = Path()
                  path.moveTo(x, cy + sign * dist / 2)
                  path.lineTo(x, cy - sign * dist / 2)
                  send(path, (ms * 2f / gain).toLong().coerceIn(25L, 200L))
              }
          }
          EOF

          cat > app/src/main/java/app/swipeboost/MainActivity.kt <<'EOF'
          package app.swipeboost

          import android.app.Activity
          import android.content.Intent
          import android.os.Bundle
          import android.provider.Settings
          import android.widget.Button
          import android.widget.CheckBox
          import android.widget.LinearLayout
          import android.widget.ScrollView
          import android.widget.SeekBar
          import android.widget.TextView

          class MainActivity : Activity() {
              private lateinit var status: TextView
              private lateinit var onBox: CheckBox
              private val sp by lazy { getSharedPreferences("cfg", MODE_PRIVATE) }

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  val pad = (20 * resources.displayMetrics.density).toInt()
                  val root = LinearLayout(this)
                  root.orientation = LinearLayout.VERTICAL
                  root.setPadding(pad, pad * 2, pad, pad)

                  fun label(t: String, size: Float = 16f): TextView {
                      val tv = TextView(this)
                      tv.text = t
                      tv.textSize = size
                      tv.setPadding(0, pad / 2, 0, 0)
                      root.addView(tv)
                      return tv
                  }

                  fun slider(title: String, key: String, min: Int, max: Int, def: Int, unit: String, prefix: String) {
                      val tv = label("")
                      val bar = SeekBar(this)
                      bar.max = max - min
                      bar.progress = sp.getInt(key, def) - min
                      tv.text = "$title $prefix${bar.progress + min}$unit"
                      bar.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                          override fun onProgressChanged(s: SeekBar?, p: Int, fromUser: Boolean) {
                              sp.edit().putInt(key, p + min).apply()
                              tv.text = "$title $prefix${p + min}$unit"
                          }
                          override fun onStartTrackingTouch(s: SeekBar?) {}
                          override fun onStopTrackingTouch(s: SeekBar?) {}
                      })
                      root.addView(bar)
                  }

                  fun check(title: String, key: String, def: Boolean): CheckBox {
                      val c = CheckBox(this)
                      c.text = title
                      c.isChecked = sp.getBoolean(key, def)
                      c.setOnCheckedChangeListener { _, b -> sp.edit().putBoolean(key, b).apply() }
                      root.addView(c)
                      return c
                  }

                  label("滑動放大器", 26f)
                  status = label("")
                  label("在範圍內輕輕一滑，畫面就會滑出放大好幾倍的距離。點一下和長按會自動轉給下面的 App。")

                  val open = Button(this)
                  open.text = "開啟無障礙設定"
                  open.setOnClickListener { startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)) }
                  root.addView(open)

                  onBox = check("啟用滑動放大", "on", true)
                  slider("倍率", "gain", 2, 20, 8, "", "×")
                  slider("範圍寬度", "wp", 10, 100, 40, "%", "")
                  slider("範圍高度", "hp", 20, 100, 70, "%", "")
                  check("顯示範圍（找位置用）", "show", false)

                  val side = Button(this)
                  side.text = "切換範圍在左邊或右邊"
                  side.setOnClickListener {
                      sp.edit().putBoolean("left", !sp.getBoolean("left", false)).apply()
                  }
                  root.addView(side)

                  val scroll = ScrollView(this)
                  scroll.addView(root)
                  setContentView(scroll)
              }

              override fun onResume() {
                  super.onResume()
                  onBox.isChecked = sp.getBoolean("on", true)
                  val enabled = Settings.Secure.getString(contentResolver, Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES) ?: ""
                  status.text = if (enabled.contains(packageName)) "狀態：已啟用" else "狀態：尚未啟用"
              }
          }
          EOF
      - name: Install SDK parts
        run: |
          yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses > /dev/null || true
          "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" "platforms;android-34" "build-tools;34.0.0" || true
      - name: Build
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: SwipeBoost
          path: app/build/outputs/apk/debug/app-debug.apk
