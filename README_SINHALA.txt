SMART TASK DASHBOARD v1.1.0 — WINDOWS 10 / WINDOWS 11

මෙම ZIP ගොනුව Source Code සහ GitHub Actions මගින් Windows Setup.exe සෑදීමට අවශ්‍ය Build files අඩංගු කරයි. මෙය දැනටමත් සකස් කළ Setup.exe එකක් නොවේ.

නව පහසුකම්:
1. මාසික දින දර්ශනය (Calendar) — දිනයක් තෝරා එදිනට ඇති කාර්ය ගණන සහ විස්තර බලන්න.
2. හෙටට කල් දැමීම — කාර්ය පේළියේ හෝ ලැයිස්තුවෙන් “හෙටට කල් දමන්න” තෝරන්න. වේලාව පවත්වාගෙන දිනය හෙටට මාරු කර Reminder එක යළි ගණනය කරයි.
3. Preset කරුණු Tick කර දිනය/වේලාව සමඟ එකතු කිරීම.
4. අද / හෙට / අනිද්දා / ප්‍රමාද වූ කාර්ය KPI කාඩ්පත්.
5. Reminder popup, ශබ්ද දැනුම්දීම සහ විනාඩි 10 Snooze.
6. Done / Pending, සංස්කරණය, මකා දැමීම, Backup / Restore.
7. දත්ත %APPDATA%\SmartTaskDashboard තුළ සුරැකේ. Uninstall කළත් පරිශීලක දත්ත මකා නොදමයි.

GITHUB හරහා SETUP.EXE සෑදීම:
1. ZIP එක Extract කරන්න.
2. Extract කළ ෆෝල්ඩරය ඇතුළත ඇති සියලුම ගොනු සහ .github ෆෝල්ඩරය GitHub repository එකේ root එකට upload කරන්න.
3. GitHub repository → Actions → Build Windows Setup තෝරන්න.
4. Run workflow ඔබන්න (push එකකින්ද workflow ක්‍රියාත්මක වේ).
5. Build සාර්ථක වූ පසු Actions run එකේ Artifacts යටතේ SmartTaskDashboard-Setup download කරන්න.
6. ZIP artifact එක Extract කර SmartTaskDashboard_Setup_1.1.0.exe ධාවනය කරන්න.

සටහන: Build එක Windows GitHub runner එකකදී සිදුවන බැවින් ස්ථාපනය කරන පරිගණකයට Python අවශ්‍ය නොවේ. මෙම පරිසරයේ Windows GUI/Installer ධාවනය කර පරීක්ෂා කළ නොහැක.
