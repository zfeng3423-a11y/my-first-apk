name: BuildAttendance
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
        with:
          packages: platform-tools
      - run: |
          yes | sdkmanager --licenses >/dev/null || true
          sdkmanager "platforms;android-34" "build-tools;34.0.0"
          mkdir -p app/src/main/java/com/example/attendance
          printf '%s\n' 'pluginManagement{repositories{google();mavenCentral();gradlePluginPortal()}}' 'dependencyResolutionManagement{repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS);repositories{google();mavenCentral()}}' 'rootProject.name="AttendanceApp"' 'include ":app"' > settings.gradle
          echo 'plugins{id "com.android.application" version "8.5.2" apply false}' > build.gradle
          echo 'plugins{id "com.android.application"};android{namespace "com.example.attendance";compileSdk 34;defaultConfig{applicationId "com.example.attendance";minSdk 26;targetSdk 34;versionCode 1;versionName "1.0"}}' > app/build.gradle
          echo '<?xml version="1.0" encoding="utf-8"?><manifest xmlns:android="http://schemas.android.com/apk/res/android"><application android:label="考勤打卡" android:theme="@android:style/Theme.Material.Light.NoActionBar"><activity android:name=".MainActivity" android:exported="true"><intent-filter><action android:name="android.intent.action.MAIN"/><category android:name="android.intent.category.LAUNCHER"/></intent-filter></activity></application></manifest>' > app/src/main/AndroidManifest.xml
          cat > app/src/main/java/com/example/attendance/MainActivity.java << 'JAVA'
          package com.example.attendance;
          import android.app.*;
          import android.content.*;
          import android.graphics.*;
          import android.graphics.drawable.*;
          import android.os.*;
          import android.view.*;
          import android.widget.*;
          import java.time.*;
          import java.time.format.*;
          import java.util.*;

          public class MainActivity extends Activity {
              SharedPreferences sp;
              TextView tvClock, tvDate, tvStatus, tvIn, tvOut, tvEval, tvDur, tvRule;
              Button btnIn, btnOut, btnReset;
              LinearLayout llHistory;
              DateTimeFormatter TF = DateTimeFormatter.ofPattern("HH:mm:ss");
              DateTimeFormatter HM = DateTimeFormatter.ofPattern("HH:mm");

              int dp(int v) { return Math.round(v * getResources().getDisplayMetrics().density); }
              GradientDrawable bg(int color, int radius) {
                  GradientDrawable g = new GradientDrawable();
                  g.setColor(color);
                  g.setCornerRadius(dp(radius));
                  return g;
              }
              LinearLayout card(int pad) {
                  LinearLayout l = new LinearLayout(this);
                  l.setOrientation(LinearLayout.VERTICAL);
                  l.setPadding(dp(pad), dp(pad), dp(pad), dp(pad));
                  l.setBackground(bg(Color.WHITE, 16));
                  LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(-1, -2);
                  lp.bottomMargin = dp(12);
                  l.setLayoutParams(lp);
                  return l;
              }

              protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  sp = getSharedPreferences("att", MODE_PRIVATE);
                  ScrollView sv = new ScrollView(this);
                  sv.setBackgroundColor(Color.rgb(243, 245, 249));
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setPadding(dp(18), dp(24), dp(18), dp(24));
                  sv.addView(root);
                  setContentView(sv);

                  tvClock = new TextView(this);
                  tvClock.setTextSize(42);
                  tvClock.setTypeface(Typeface.DEFAULT_BOLD);
                  tvClock.setTextColor(Color.rgb(17, 24, 39));
                  tvClock.setGravity(Gravity.CENTER);
                  root.addView(tvClock);

                  tvDate = new TextView(this);
                  tvDate.setTextSize(15);
                  tvDate.setTextColor(Color.rgb(107, 114, 128));
                  tvDate.setGravity(Gravity.CENTER);
                  tvDate.setPadding(0, dp(4), 0, dp(18));
                  root.addView(tvDate);

                  LinearLayout c1 = card(18);
                  tvStatus = new TextView(this);
                  tvStatus.setTextSize(20);
                  tvStatus.setTypeface(Typeface.DEFAULT_BOLD);
                  c1.addView(tvStatus);

                  tvIn = new TextView(this); tvIn.setTextSize(16); tvIn.setPadding(0, dp(12), 0, 0);
                  tvOut = new TextView(this); tvOut.setTextSize(16); tvOut.setPadding(0, dp(6), 0, 0);
                  tvEval = new TextView(this); tvEval.setTextSize(15); tvEval.setPadding(0, dp(8), 0, 0);
                  tvDur = new TextView(this); tvDur.setTextSize(15); tvDur.setPadding(0, dp(4), 0, 0);
                  tvRule = new TextView(this); tvRule.setTextSize(14); tvRule.setTextColor(Color.rgb(107, 114, 128)); tvRule.setPadding(0, dp(10), 0, 0);
                  tvRule.setOnClickListener(v -> editRule());
                  c1.addView(tvIn); c1.addView(tvOut); c1.addView(tvEval); c1.addView(tvDur); c1.addView(tvRule);
                  root.addView(c1);

                  LinearLayout row = new LinearLayout(this);
                  row.setOrientation(LinearLayout.HORIZONTAL);
                  LinearLayout.LayoutParams rlp = new LinearLayout.LayoutParams(-1, dp(54));
                  rlp.bottomMargin = dp(10);
                  row.setLayoutParams(rlp);

                  btnIn = new Button(this); btnIn.setText("上班打卡"); btnIn.setTextColor(Color.WHITE); btnIn.setTextSize(17); btnIn.setTypeface(Typeface.DEFAULT_BOLD); btnIn.setBackground(bg(Color.rgb(37, 99, 235), 14)); btnIn.setOnClickListener(v -> punch(true));
                  btnOut = new Button(this); btnOut.setText("下班打卡"); btnOut.setTextColor(Color.WHITE); btnOut.setTextSize(17); btnOut.setTypeface(Typeface.DEFAULT_BOLD); btnOut.setBackground(bg(Color.rgb(234, 88, 12), 14)); btnOut.setOnClickListener(v -> punch(false));

                  LinearLayout.LayoutParams blp1 = new LinearLayout.LayoutParams(0, -1, 1); blp1.rightMargin = dp(8);
                  LinearLayout.LayoutParams blp2 = new LinearLayout.LayoutParams(0, -1, 1);
                  row.addView(btnIn, blp1);
                  row.addView(btnOut, blp2);
                  root.addView(row);

                  btnReset = new Button(this);
                  btnReset.setText("重置今日打卡");
                  btnReset.setAllCaps(false);
                  btnReset.setTextColor(Color.rgb(107, 114, 128));
                  btnReset.setBackground(bg(Color.rgb(229, 231, 235), 12));
                  LinearLayout.LayoutParams resetLp = new LinearLayout.LayoutParams(-1, dp(42));
                  resetLp.bottomMargin = dp(12);
                  btnReset.setOnClickListener(v -> resetToday());
                  root.addView(btnReset, resetLp);

                  LinearLayout c2 = card(16);
                  TextView th = new TextView(this);
                  th.setText("打卡记录（最近 30 天）");
                  th.setTextSize(17);
                  th.setTypeface(Typeface.DEFAULT_BOLD);
                  th.setTextColor(Color.rgb(17, 24, 39));
                  th.setPadding(0, 0, 0, dp(8));
                  c2.addView(th);
                  llHistory = new LinearLayout(this);
                  llHistory.setOrientation(LinearLayout.VERTICAL);
                  c2.addView(llHistory);
                  root.addView(c2);

                  refresh();
                  Handler h = new Handler(Looper.getMainLooper());
                  Runnable tick = new Runnable() {
                      public void run() {
                          tvClock.setText(LocalTime.now().format(TF));
                          if (!LocalDate.now().toString().equals(sp.getString("today_date", ""))) refresh();
                          h.postDelayed(this, 1000);
                      }
                  };
                  h.post(tick);
              }

              void ensureToday(String ds) {
                  if (!ds.equals(sp.getString("today_date", ""))) {
                      sp.edit().putString("today_date", ds).putString("today_in", "").putString("today_out", "").apply();
                  }
              }

              void punch(boolean isIn) {
                  String ds = LocalDate.now().toString();
                  ensureToday(ds);
                  LocalTime now = LocalTime.now();
                  String tm = now.format(TF);
                  if (isIn) {
                      if (!sp.getString("today_in", "").isEmpty()) {
                          Toast.makeText(this, "今天已经打过上班卡了", Toast.LENGTH_SHORT).show();
                          return;
                      }
                      sp.edit().putString("today_in", tm).apply();
                      saveTodayToHistory(ds);
                      Toast.makeText(this, "上班打卡成功 " + now.format(HM), Toast.LENGTH_SHORT).show();
                  } else {
                      if (sp.getString("today_in", "").isEmpty()) {
                          Toast.makeText(this, "请先打上班卡", Toast.LENGTH_SHORT).show();
                          return;
                      }
                      if (!sp.getString("today_out", "").isEmpty()) {
                          Toast.makeText(this, "今天已经打过下班卡了", Toast.LENGTH_SHORT).show();
                          return;
                      }
                      sp.edit().putString("today_out", tm).apply();
                      saveTodayToHistory(ds);
                      Toast.makeText(this, "下班打卡成功 " + now.format(HM), Toast.LENGTH_SHORT).show();
                  }
                  refresh();
              }

              void resetToday() {
                  String ds = LocalDate.now().toString();
                  ensureToday(ds);
                  if (sp.getString("today_in", "").isEmpty() && sp.getString("today_out", "").isEmpty()) {
                      Toast.makeText(this, "今天还没有打卡记录", Toast.LENGTH_SHORT).show();
                      return;
                  }
                  sp.edit().putString("today_in", "").putString("today_out", "").apply();
                  List<String> list = loadHistory();
                  list.removeIf(s -> s.startsWith(ds + "|"));
                  sp.edit().putString("history", String.join("\n", list)).apply();
                  refresh();
                  Toast.makeText(this, "已重置今日打卡", Toast.LENGTH_SHORT).show();
              }

              List<String> loadHistory() {
                  String h = sp.getString("history", "");
                  List<String> list = new ArrayList<>();
                  if (!h.isEmpty()) for (String s : h.split("\n")) if (!s.trim().isEmpty()) list.add(s);
                  return list;
              }

              void saveTodayToHistory(String ds) {
                  List<String> list = loadHistory();
                  String rec = ds + "|" + sp.getString("today_in", "") + "|" + sp.getString("today_out", "");
                  list.removeIf(s -> s.startsWith(ds + "|"));
                  list.add(rec);
                  Collections.sort(list, (a, b) -> b.compareTo(a));
                  if (list.size() > 60) list = new ArrayList<>(list.subList(0, 60));
                  sp.edit().putString("history", String.join("\n", list)).apply();
              }

              String evalText(String in, String out, String sStd, String eStd) {
                  if (in.isEmpty()) return "暂无";
                  try {
                      LocalTime it = LocalTime.parse(in, TF);
                      LocalTime st = LocalTime.parse(sStd, HM);
                      StringBuilder sb = new StringBuilder();
                      if (it.isAfter(st)) {
                          long sec = Duration.between(st, it).getSeconds();
                          long min = (sec + 59) / 60;
                          sb.append("迟到 ").append(min).append(" 分钟");
                      } else {
                          sb.append("上班正常");
                      }
                      if (!out.isEmpty()) {
                          LocalTime ot = LocalTime.parse(out, TF);
                          LocalTime et = LocalTime.parse(eStd, HM);
                          sb.append(" · ");
                          if (ot.isBefore(et)) {
                              long sec = Duration.between(ot, et).getSeconds();
                              long min = (sec + 59) / 60;
                              sb.append("早退 ").append(min).append(" 分钟");
                          } else {
                              sb.append("下班正常");
                          }
                      }
                      return sb.toString();
                  } catch (Exception e) { return "数据异常"; }
              }

              String durText(String in, String out) {
                  if (in.isEmpty() || out.isEmpty()) return "--";
                  try {
                      LocalTime it = LocalTime.parse(in, TF);
                      LocalTime ot = LocalTime.parse(out, TF);
                      long sec = Duration.between(it, ot).getSeconds();
                      if (sec < 0) sec += 86400;
                      return (sec / 3600) + " 小时 " + ((sec % 3600) / 60) + " 分";
                  } catch (Exception e) { return "--"; }
              }

              String weekName(int w) {
                  String[] arr = {"周一","周二","周三","周四","周五","周六","周日"};
                  return arr[Math.max(0, Math.min(6, w - 1))];
              }

              void renderHistory() {
                  llHistory.removeAllViews();
                  List<String> list = loadHistory();
                  if (list.isEmpty()) {
                      TextView tv = new TextView(this);
                      tv.setText("暂无打卡记录");
                      tv.setTextColor(Color.rgb(156, 163, 175));
                      tv.setTextSize(15);
                      tv.setPadding(0, dp(6), 0, dp(6));
                      llHistory.addView(tv);
                      return;
                  }
                  int n = Math.min(30, list.size());
                  for (int i = 0; i < n; i++) {
                      String[] p = list.get(i).split("\\|", -1);
                      String ds = p.length > 0 ? p[0] : "";
                      String in = p.length > 1 ? p[1] : "";
                      String out = p.length > 2 ? p[2] : "";
                      String hmIn = in.length() >= 5 ? in.substring(0, 5) : "--:--";
                      String hmOut = out.length() >= 5 ? out.substring(0, 5) : "--:--";
                      TextView tv = new TextView(this);
                      tv.setText(ds + "  " + hmIn + " → " + hmOut + "  " + durText(in, out));
                      tv.setTextSize(14);
                      tv.setTextColor(Color.rgb(55, 65, 81));
                      tv.setPadding(0, dp(8), 0, dp(8));
                      llHistory.addView(tv);
                      View line = new View(this);
                      line.setBackgroundColor(Color.rgb(229, 231, 235));
                      line.setLayoutParams(new LinearLayout.LayoutParams(-1, dp(1)));
                      llHistory.addView(line);
                  }
              }

              void refresh() {
                  LocalDate d = LocalDate.now();
                  String ds = d.toString();
                  ensureToday(ds);
                  tvDate.setText(d.getYear() + "年" + d.getMonthValue() + "月" + d.getDayOfMonth() + "日 · " + weekName(d.getDayOfWeek().getValue()));

                  String in = sp.getString("today_in", "");
                  String out = sp.getString("today_out", "");
                  String sStd = sp.getString("start_std", "09:00");
                  String eStd = sp.getString("end_std", "18:00");

                  tvRule.setText("标准上下班：" + sStd + " - " + eStd + "（点击修改）");
                  tvIn.setText("上班打卡：" + (in.isEmpty() ? "未打卡" : in));
                  tvOut.setText("下班打卡：" + (out.isEmpty() ? "未打卡" : out));

                  if (in.isEmpty()) {
                      tvStatus.setText("今日状态：未打卡");
                      tvStatus.setTextColor(Color.rgb(107, 114, 128));
                  } else if (out.isEmpty()) {
                      tvStatus.setText("今日状态：工作中");
                      tvStatus.setTextColor(Color.rgb(37, 99, 235));
                  } else {
                      tvStatus.setText("今日状态：已下班");
                      tvStatus.setTextColor(Color.rgb(22, 163, 74));
                  }
                  tvEval.setText("考勤判定：" + evalText(in, out, sStd, eStd));
                  tvDur.setText("今日工时：" + durText(in, out));
                  renderHistory();
              }

              void editRule() {
                  String[] a = sp.getString("start_std", "09:00").split(":");
                  String[] b = sp.getString("end_std", "18:00").split(":");
                  int sh = Integer.parseInt(a[0]), sm = Integer.parseInt(a[1]);
                  int eh = Integer.parseInt(b[0]), em = Integer.parseInt(b[1]);
                  new TimePickerDialog(this, (v1, h1, m1) -> {
                      sp.edit().putString("start_std", String.format("%02d:%02d", h1, m1)).apply();
                      new TimePickerDialog(this, (v2, h2, m2) -> {
                          sp.edit().putString("end_std", String.format("%02d:%02d", h2, m2)).apply();
                          refresh();
                      }, eh, em, true).show();
                  }, sh, sm, true).show();
              }
          }
          JAVA
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: attendance-apk
          path: app/build/outputs/apk/debug/app-debug.apk
