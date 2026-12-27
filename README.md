name: APK olustur
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.7' }
      - name: Dosyalari yaz
        run: |
          mkdir -p app/src/main/java/com/maskot app/src/main/res/xml app/src/main/assets web
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'com.maskot'
            compileSdk 34
            defaultConfig { applicationId 'com.maskot'; minSdk 26; targetSdk 33; versionCode 1; versionName '1.0' }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
            <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
            <uses-permission android:name="android.permission.INTERNET"/>
            <queries><intent><action android:name="android.intent.action.MAIN"/><category android:name="android.intent.category.LAUNCHER"/></intent><intent><action android:name="android.intent.action.MAIN"/><category android:name="android.intent.category.HOME"/></intent></queries>
            <application android:label="Maskot" android:theme="@android:style/Theme.DeviceDefault">
              <activity android:name=".MainActivity" android:exported="true">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
              <activity android:name=".ChatActivity" android:theme="@android:style/Theme.DeviceDefault.Dialog" android:taskAffinity="" android:excludeFromRecents="true" android:windowSoftInputMode="adjustResize"/>
              <service android:name=".MascotService"/>
            </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/maskot/MainActivity.java <<'EOF'
          package com.maskot;
          import android.app.Activity;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.provider.Settings;
          import android.view.Gravity;
          import android.widget.*;

          public class MainActivity extends Activity {
            protected void onCreate(Bundle b) {
              super.onCreate(b);
              LinearLayout l = new LinearLayout(this);
              l.setOrientation(LinearLayout.VERTICAL);
              l.setGravity(Gravity.CENTER);
              Switch power = new Switch(this); power.setText("Maskot açık  ");
              power.setChecked(MascotService.me != null);
              Button pick = new Button(this); pick.setText("Karakter seç");
              pick.setOnClickListener(v -> startActivityForResult(
                  new Intent(Intent.ACTION_OPEN_DOCUMENT).addCategory(Intent.CATEGORY_OPENABLE).setType("image/*"), 1));
              EditText key = new EditText(this); key.setHint("Gemini API anahtarı (18+, isteğe bağlı)");
              key.setSingleLine();
              key.setText(getSharedPreferences("m", 0).getString("key", ""));
              Button save = new Button(this); save.setText("Anahtarı kaydet");
              save.setOnClickListener(v -> getSharedPreferences("m", 0).edit()
                  .putString("key", key.getText().toString().trim()).apply());
              Button pick2 = new Button(this); pick2.setText("İkinci poz seç (göz/kol)");
              pick2.setOnClickListener(v -> startActivityForResult(
                  new Intent(Intent.ACTION_OPEN_DOCUMENT).addCategory(Intent.CATEGORY_OPENABLE).setType("image/*"), 2));
              Button pick3 = new Button(this); pick3.setText("3D model seç (.vrm)");
              pick3.setOnClickListener(v -> startActivityForResult(
                  new Intent(Intent.ACTION_OPEN_DOCUMENT).addCategory(Intent.CATEGORY_OPENABLE).setType("*/*"), 3));
              l.addView(pick3); l.addView(pick); l.addView(pick2); l.addView(key); l.addView(save);
              power.setOnCheckedChangeListener((v, on) -> {
                if (!on) {
                  stopService(new Intent(this, MascotService.class));
                } else if (!Settings.canDrawOverlays(this)) {
                  power.setChecked(false);
                  startActivity(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                      Uri.parse("package:" + getPackageName())));
                } else {
                  startForegroundService(new Intent(this, MascotService.class));
                }
              });
              TextView label = new TextView(this); label.setText("Boyut");
              label.setGravity(Gravity.CENTER);
              SeekBar size = new SeekBar(this);
              size.setMax(150);
              size.setProgress(getSharedPreferences("m", 0).getInt("size", 100) - 50);
              size.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                public void onProgressChanged(SeekBar bar, int value, boolean user) {
                  getSharedPreferences("m", 0).edit().putInt("size", value + 50).apply();
                  if (MascotService.me != null) MascotService.me.resize();
                }
                public void onStartTrackingTouch(SeekBar bar) {}
                public void onStopTrackingTouch(SeekBar bar) {}
              });
              l.addView(power);
              l.addView(label); l.addView(size, new LinearLayout.LayoutParams(-1, -2));
              setContentView(l);
            }

            protected void onActivityResult(int req, int res, Intent data) {
              if (res != RESULT_OK || data == null) return;
              try (java.io.InputStream in = getContentResolver().openInputStream(data.getData());
                   java.io.OutputStream out = openFileOutput(req == 3 ? "model.vrm" : req == 2 ? "girl2.img" : "girl.img", 0)) {
                byte[] buf = new byte[8192];
                for (int n; (n = in.read(buf)) > 0; ) out.write(buf, 0, n);
                if (req == 1) { deleteFile("girl2.img"); deleteFile("model.vrm"); }
                Toast.makeText(this, "Seçildi, maskotu kapatıp aç", Toast.LENGTH_SHORT).show();
              } catch (Exception e) {
                Toast.makeText(this, "Resim açılamadı", Toast.LENGTH_SHORT).show();
              }
            }
          }
          EOF
          cat > app/src/main/java/com/maskot/MascotService.java <<'EOF'
          package com.maskot;
          import android.animation.ValueAnimator;
          import android.app.*;
          import android.content.Intent;
          import android.graphics.*;
          import android.os.*;
          import android.util.DisplayMetrics;
          import android.view.*;
          import java.util.Random;

          public class MascotService extends Service {
            // Ekran görüntüsündeki (1080x2436) oturma noktaları
            static final int[][] SPOTS = {{290,236},{665,778},{913,778},{190,1082},{392,1082},
                {665,1048},{913,1048},{665,1318},{540,1628},{170,2180},{910,2180}};
            static final String[] LINES = {"Hehe!", "Merhaba~", "Gıdıklanıyorum!", "Ne yapıyorsun?", "Buradayım!"};
            final Handler handler = new Handler(Looper.getMainLooper());
            final Random random = new Random();
            WindowManager wm;
            WindowManager.LayoutParams p;
            Girl girl;
            android.widget.FrameLayout box;
            android.webkit.WebView web;
            boolean faceLeft, sitting;
            String sent = "";

            java.io.InputStream open(String name) throws java.io.IOException {
              return name.equals("model.vrm") ? openFileInput(name) : getAssets().open(name);
            }

            void model() {
              if (web != null) { box.removeView(web); web.destroy(); web = null; }
              sent = "";
              if (!getFileStreamPath("model.vrm").exists()) return;
              web = new android.webkit.WebView(this);
              web.setBackgroundColor(0);
              web.getSettings().setJavaScriptEnabled(true);
              web.setWebViewClient(new android.webkit.WebViewClient() {
                public android.webkit.WebResourceResponse shouldInterceptRequest(
                    android.webkit.WebView v, android.webkit.WebResourceRequest r) {
                  String n = r.getUrl().getLastPathSegment();
                  if (!"app.local".equals(r.getUrl().getHost()) || n == null) return null;
                  String type = n.endsWith(".html") ? "text/html" : n.endsWith(".js") ? "text/javascript" : "model/gltf-binary";
                  try { return new android.webkit.WebResourceResponse(type, null, open(n)); }
                  catch (java.io.IOException e) { return null; }
                }
              });
              web.loadUrl("https://app.local/index.html");
              box.addView(web, 0);
            }

            void sync() {
              if (web == null) return;
              String state = girl.sleeping ? "sleep" : girl.jumping ? "jump" : girl.walking ? "walk"
                  : sitting && !girl.dragging ? "sit" : "idle";
              String call = "window.setState&&setState('" + state + "'," + (faceLeft ? -1 : 1) + ")";
              long now = SystemClock.uptimeMillis();
              if (call.equals(sent) && now - sentAt < 500) return;
              sent = call; sentAt = now;
              web.evaluateJavascript(call, null);
            }
            long sentAt;
            ValueAnimator jump;
            int w, h;

            public IBinder onBind(Intent i) { return null; }

            DisplayMetrics screen() {
              DisplayMetrics m = new DisplayMetrics();
              wm.getDefaultDisplay().getRealMetrics(m);
              return m;
            }

            static MascotService me;
            Bitmap picture, pose;
            boolean keyboard, home = true;
            long lastHop;
            // erişilebilirlik servisinin bulduğu yerler (piksel)
            java.util.List<int[]> spots = new java.util.ArrayList<>(), lines = new java.util.ArrayList<>();

            void setHome(boolean now) {
              if (now == home) return;
              home = now;
              if (!home && !keyboard) {
                if (jump != null) jump.cancel();
                girl.walking = girl.sleeping = girl.jumping = false;
                DisplayMetrics m = screen();
                jumpTo(m.widthPixels - w, m.heightPixels / 2);
              }
            }

            // ana ekran sayfası kayınca karşı tarafa atla
            void hop() {
              if (keyboard || !home || girl.dragging || SystemClock.uptimeMillis() - lastHop < 900) return;
              lastHop = SystemClock.uptimeMillis();
              if (jump != null) jump.cancel();
              girl.walking = girl.sleeping = girl.jumping = false;
              int width = screen().widthPixels;
              jumpTo(p.x + w / 2 < width / 2 ? width - w - 20 : 20, p.y);
            }
            // ince çizgiler: {y, sol x, sağ x}
            static final int[][] PATHS = {{236,90,490},{1628,90,990},{2135,60,1020}};
            final Runnable hush = () -> { girl.say = null; girl.invalidate(); };

            void keyboard(boolean open) {
              if (open == keyboard) return;
              keyboard = open;
              if (!open) return;
              if (jump != null) jump.cancel();
              girl.sleeping = girl.walking = girl.jumping = false;
              jumpTo(screen().widthPixels - w, h / 3);
            }

            void walk(int y, int from, int to) {
              jumpTo(from, y);
              handler.postDelayed(() -> {
                if (keyboard || girl.dragging || girl.sleeping || Math.abs(p.y - y) > 5) return;
                girl.walking = true;
                sitting = false;
                faceLeft = to < p.x;
                jump = ValueAnimator.ofInt(p.x, to);
                jump.setDuration(3500);
                jump.setInterpolator(new android.view.animation.LinearInterpolator());
                jump.addUpdateListener(a -> {
                  p.x = (int) a.getAnimatedValue();
                  wm.updateViewLayout(box, p);
                  if (a.getAnimatedFraction() >= 1) girl.walking = false;
                });
                jump.start();
              }, 1800);
            }

            Bitmap load(String name) {
              BitmapFactory.Options o = new BitmapFactory.Options();
              String path = getFileStreamPath(name).getPath();
              o.inJustDecodeBounds = true;
              BitmapFactory.decodeFile(path, o);
              o.inSampleSize = Math.max(1, Math.max(o.outWidth, o.outHeight) / 600);
              o.inJustDecodeBounds = false;
              return BitmapFactory.decodeFile(path, o);
            }

            public int onStartCommand(Intent i, int flags, int id) {
              picture = load("girl.img");
              pose = load("girl2.img");
              model();
              girl.invalidate();
              return START_NOT_STICKY;
            }

            void resize() {
              DisplayMetrics m = screen();
              float k = Math.min(m.widthPixels, m.heightPixels) / 1080f
                  * getSharedPreferences("m", 0).getInt("size", 100) / 100f;
              w = (int) (180 * k); h = (int) (230 * k);
              p.width = w; p.height = h;
              wm.updateViewLayout(box, p);
            }

            void speak(String text) {
              girl.sleeping = false;
              girl.say = text;
              girl.invalidate();
              handler.removeCallbacks(hush);
              handler.postDelayed(hush, 3500);
            }

            public void onCreate() {
              super.onCreate();
              me = this;
              NotificationManager nm = getSystemService(NotificationManager.class);
              nm.createNotificationChannel(new NotificationChannel("m", "Maskot", NotificationManager.IMPORTANCE_LOW));
              startForeground(1, new Notification.Builder(this, "m")
                  .setSmallIcon(android.R.drawable.star_on).setContentTitle("Maskot dolaşıyor").build());
              wm = (WindowManager) getSystemService(WINDOW_SERVICE);
              DisplayMetrics m = screen();
              float s = Math.min(m.widthPixels, m.heightPixels) / 1080f;
              w = (int) (180 * s); h = (int) (230 * s);
              p = new WindowManager.LayoutParams(w, h,
                  WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
                  WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE
                      | WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN
                      | WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS,
                  PixelFormat.TRANSLUCENT);
              p.gravity = Gravity.TOP | Gravity.LEFT;
              if (Build.VERSION.SDK_INT >= 28)
                p.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
              p.windowAnimations = 0;
              p.x = m.widthPixels / 2; p.y = m.heightPixels / 3;
              girl = new Girl();
              p.flags |= WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED;
              box = new android.widget.FrameLayout(this);
              box.addView(girl);
              wm.addView(box, p);
              resize();
              handler.postDelayed(tick, 1000);
            }

            final Runnable tick = new Runnable() {
              public void run() {
                DisplayMetrics m = screen();
                long wait = 5000;
                girl.sleeping = girl.walking = false;
                int mood = random.nextInt(8);
                if (keyboard) {
                  wait = 1000;
                } else if (!home) {
                  jumpTo(m.widthPixels - w, m.heightPixels / 2);
                } else if (m.widthPixels > m.heightPixels) {
                  jumpTo(m.widthPixels - w, m.heightPixels - h);
                } else if (mood == 0) {
                  girl.sleeping = true;
                  wait = 15000;
                } else if (mood <= 3 && !lines.isEmpty()) {
                  int[] line = lines.get(random.nextInt(lines.size()));
                  walk(line[0] - h, line[1], line[2] - w);
                  wait = 8000;
                } else if (mood <= 3 && spots.isEmpty()) {
                  int[] path = PATHS[random.nextInt(PATHS.length)];
                  int left = path[1] * m.widthPixels / 1080, right = path[2] * m.widthPixels / 1080 - w;
                  walk(path[0] * m.heightPixels / 2436 - h, left, right);
                  wait = 8000;
                } else {
                  if (mood == 3) speak("Uykum geldi...");
                  int x, y;
                  if (spots.isEmpty()) {
                    int[] spot = SPOTS[random.nextInt(SPOTS.length)];
                    x = spot[0] * m.widthPixels / 1080; y = spot[1] * m.heightPixels / 2436;
                  } else {
                    int[] spot = spots.get(random.nextInt(spots.size()));
                    x = spot[0]; y = spot[1];
                  }
                  jumpTo(x - w / 2, y - h * 82 / 100);
                  sitting = true;
                }
                handler.postDelayed(this, wait);
              }
            };

            void jumpTo(int x, int y) {
              if (girl.dragging || (p.x == x && p.y == y)) return;
              sitting = false;
              if (x != p.x) faceLeft = x < p.x;
              final int fromX = p.x, fromY = p.y;
              jump = ValueAnimator.ofFloat(0, 1);
              // uzaklığa göre süre, yumuşak hızlanıp yavaşlama
              jump.setDuration(700 + (long) Math.min(900, Math.hypot(x - fromX, y - fromY) / 2));
              jump.setInterpolator(new android.view.animation.AccelerateDecelerateInterpolator());
              jump.setStartDelay(180);
              girl.crouched = SystemClock.uptimeMillis();
              jump.addUpdateListener(a -> {
                float t = (float) a.getAnimatedValue();
                p.x = (int) (fromX + (x - fromX) * t);
                p.y = (int) (fromY + (y - fromY) * t - h * 4 * t * (1 - t));
                if (t >= 1 && girl.jumping) girl.landed = SystemClock.uptimeMillis();
                girl.jumping = t < 1;
                girl.invalidate();
                wm.updateViewLayout(box, p);
              });
              jump.start();
            }

            public void onDestroy() {
              me = null;
              handler.removeCallbacksAndMessages(null);
              if (jump != null) jump.cancel();
              wm.removeView(box);
              if (web != null) web.destroy();
              super.onDestroy();
            }

            class Girl extends View {
              final Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG | Paint.FILTER_BITMAP_FLAG);
              boolean dragging, jumping, walking, sleeping;
              long crouched, landed;
              final float[] mesh = new float[9 * 17 * 2];
              String say;
              float downX, downY;
              int startX, startY;

              Girl() { super(MascotService.this); }

              void oval(Canvas c, int color, float l, float t, float r, float b) {
                paint.setColor(color);
                c.drawOval(l, t, r, b, paint);
           
