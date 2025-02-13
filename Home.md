Application is downloaded from my TV with android. Of course with settings-split apps.

Installation is possible from TotalCmd for Android, the installation is started with the largest *.apk package, which is: "ModernTV 1.137.0-androidtv.apk".

After install, must be app launched from an external source.

Intent intent = new Intent();
intent.setAction(Intent.ACTION_MAIN);
intent.setComponent(new ComponentName("eu.moderntv.android", "cz.sledovanitv.androidtv.entry.EntryActivity"));
startActivity(intent);

To download app:
https://mackosoft.com/android/app.zip