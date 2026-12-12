# שיעור 9 — תשובות

## 1. למה ה-pipeline ב-GitHub לא יכול להריץ helm upgrade על ה-cluster שלי?
ה-pipeline רץ על מחשב של GitHub באינטרנט, וה-cluster רץ אצלי על המחשב בבית, בלי כתובת באינטרנט. לכן ה-pipeline לא יכול להגיע ל-cluster בכלל.
לעומת זאת, Argo CD יושב בתוך ה-cluster ויוצא החוצה ל-GitHub, וזה תמיד מותר. זה ההבדל בין push ל-pull.

## 2. מה ההבדל בין Sync status ל-Health status?
Sync בודק אם מה שרץ ב-cluster זהה למה שכתוב ב-Git. Health בודק אם מה שרץ באמת עובד, כלומר אם ה-pods חיים ומוכנים.
דוגמה ל-Synced וגם Degraded: כותבים ב-Git תגית של image שלא קיים ב-ghcr. Argo CD מסנכרן בדיוק את מה שכתוב, אבל ה-pod לא מצליח לעלות. ה-cluster תואם ל-Git, רק מה שכתוב ב-Git שבור.

## 3. למה helm list -n shop ריק, למרות ש-ShopList רץ?
כי Argo CD לא מריץ helm install. הוא משתמש ב-Helm רק כדי ליצור YAML מה-chart, ואת ההתקנה עושה בעצמו.
helm list מציג רק התקנות שנעשו עם helm install, ולכן לא מוצג כלום.

## 4. מה היה קורה בלי selfHeal?
selfHeal מחזיר שינויים שנעשו ביד ב-cluster. בלעדיו, אחרי kubectl scale ל-4, היו נשארים 4 pods.
Argo CD רק היה מסמן OutOfSync ומחכה שמישהו יתערב ביד ויסנכרן.

## 5. למה חוזרים עם git revert, ולא עם helm rollback או הכפתור ב-Argo CD?
כי Git הוא מקור האמת. אם חוזרים אחורה בדרך אחרת, ב-Git עדיין כתובה הגרסה החדשה, ו-selfHeal מחזיר אותה תוך שניות.
לכן חוזרים דרך Git, וגם נשאר תיעוד בהיסטוריה: מי חזרה אחורה, מתי ולמה.

## 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?
כי GitHub בנה הגנה: push שנעשה עם GITHUB_TOKEN, הטוקן של ה-workflow עצמו, לא מפעיל ריצה חדשה.
לכן אחרי ה-commit של Deploy לא התחילה ריצה נוספת ב-Actions.

## 7. למה ה-job של deploy צריך needs: build? מה היה קורה בלעדיו?
deploy צריך לחכות ששלושת ה-images ייבנו ויעלו ל-ghcr. בלי needs הוא היה רץ במקביל ל-build, וכותב ל-Git תגית שעוד לא קיימת במחסן.
אז Argo CD היה מנסה למשוך image שלא קיים, וה-pods היו נופלים ל-ImagePullBackOff.

## 8. מישהי בצוות שואלת: "מה רץ עכשיו ב-cluster?". איך תעני, בלי kubectl?
מסתכלים ב-Git. מה שכתוב שם, זה מה שרץ.
בקובץ values-registry.yaml כתובה התגית הנוכחית, וב-git log רואים את ה-commit האחרון של Deploy. אפשר גם לראות באתר של Argo CD שהסטטוס Synced ל-commit הזה.