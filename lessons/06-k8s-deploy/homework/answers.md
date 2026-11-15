# שיעור 6 — תשובות

**1.** השם `docker-backend` נוצר אוטומטית משם התיקייה של Compose, ולכן הוא לא שלנו ועלול להשתנות. עם `shoplist-backend:local` השם ברור, יציב, ותואם בדיוק למה שכתוב ב-YAML. בלי `imagePullPolicy: Never`, אם ה-image לא נמצא במחשב, Kubernetes ינסה למשוך אותו מ-Docker Hub, ייכשל, וה-pod ייתקע ב-`ImagePullBackOff`, כי ה-image הזה קיים רק אצלנו.

**2.** הרצתי:
`kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 --decode`
והתקבל `shoppass`. מכאן ש-base64 הוא רק קידוד ולא הצפנה: כל מי שיש לו גישה לקרוא את ה-Secret יכול לפענח את הסיסמה בשנייה.

**3.** האחראי הוא `postgres-pvc.yml`. ה-PVC מחובר ל-`/var/lib/postgresql/data`, והוא חי בנפרד מה-pod, ולכן הנתונים שורדים כשה-pod נמחק. הפקודה `kubectl delete pvc postgres-pvc -n shoplist` הייתה מוחקת אותם.

**4.** אם backend עולה לפני postgres, הוא לא מצליח להתחבר ונופל, ו-Kubernetes מרים אותו שוב ושוב עד ש-postgres מוכן. מה שמונע ממנו לקבל בקשות לפני הזמן הוא ה-`readinessProbe` ל-`/health`: עד שהבדיקה עוברת, ה-Service לא שולח אליו תנועה.

**5.** בדפדפן הנורית של backend הפכה לאדומה והמוצרים לא נטענו, אבל ה-pods של backend לא נפלו והמשיכו לרוץ ב-1/1. `get endpoints` הראה `<none>`, כי ה-Service מוצא pods רק לפי labels, ואף pod לא נושא את המדבקה `app: backnd`. ה-Service פשוט לא ידע לאן לשלוח.

**6.** משתני סביבה נקראים רק כשה-pod עולה, ולכן שינוי ב-ConfigMap לא מגיע ל-pods שכבר רצים. הפתרון הוא להעלות pods חדשים:
`kubectl rollout restart deployment/backend -n shoplist`

**7.** כתבנו `shoplist` 12 פעמים, פעם אחת בכל קובץ. כדי להריץ עותק ב-`shoplist-test` נצטרך לשנות את כל 12 הקבצים (13 עם `app-config.yml`). זו בדיוק החזרתיות ש-Helm פותר: כותבים את הערך פעם אחת, והוא מוזרק לכל הקבצים.