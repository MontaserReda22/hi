# تصميم هيكل قاعدة بيانات Firestore لتطبيق شغلني

يهدف هذا المستند إلى تحديد هيكل قاعدة البيانات (Schema) لتطبيق "شغلني" باستخدام Cloud Firestore. سيتم تنظيم البيانات في مجموعات (Collections) ووثائق (Documents) لضمان الكفاءة والمرونة في تخزين واسترجاع البيانات.

## 1. المستخدمون (Users Collection)

ستحتوي هذه المجموعة على معلومات المستخدمين الذين يستخدمون التطبيق، سواء كانوا عملاء أو حرفيين. يمكن تمييز نوع المستخدم داخل الوثيقة.

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `uid` | String | معرف المستخدم الفريد (من Firebase Authentication) | مفتاح الوثيقة (Document ID) |
| `name` | String | اسم المستخدم | |
| `email` | String | البريد الإلكتروني للمستخدم | اختياري |
| `phone` | String | رقم هاتف المستخدم | |
| `userType` | String | نوع المستخدم (مثال: 'client', 'worker') | لتحديد صلاحيات وعرض الواجهات |
| `profilePicture` | String | رابط صورة الملف الشخصي | اختياري، يتم تخزينه في Firebase Storage |
| `createdAt` | Timestamp | تاريخ إنشاء الحساب | |

## 2. الحرفيون (Workers Collection)

ستحتوي هذه المجموعة على معلومات مفصلة عن الحرفيين. يمكن أن تكون هذه الوثائق مرتبطة بوثائق المستخدمين (Users) إذا كان الحرفي مسجلاً كمستخدم.

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `workerId` | String | معرف الحرفي الفريد | مفتاح الوثيقة (Document ID) |
| `userId` | String | معرف المستخدم المرتبط (إذا كان الحرفي مستخدمًا) | اختياري، مرجع لمجموعة Users |
| `name` | String | اسم الحرفي | |
| `job` | String | نوع الحرفة (مثال: 'سباكة', 'كهرباء') | |
| `rating` | Double | متوسط تقييم الحرفي | يتم تحديثه بناءً على تقييمات العملاء |
| `phone` | String | رقم هاتف الحرفي | |
| `bio` | String | نبذة عن الحرفي وخبراته | |
| `previousWorkImages` | Array of Strings | قائمة بروابط صور أعمال سابقة | يتم تخزين الصور في Firebase Storage |
| `location` | GeoPoint | موقع الحرفي الجغرافي | اختياري، لإمكانيات البحث القائمة على الموقع |
| `isAvailable` | Boolean | حالة توفر الحرفي | |

## 3. المنشورات (Posts Collection)

ستحتوي هذه المجموعة على المنشورات التي يضيفها الحرفيون لعرض أعمالهم.

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `postId` | String | معرف المنشور الفريد | مفتاح الوثيقة (Document ID) |
| `workerId` | String | معرف الحرفي الذي نشر المنشور | مرجع لمجموعة Workers |
| `description` | String | وصف المنشور | |
| `images` | Array of Strings | قائمة بروابط صور المنشور | يتم تخزين الصور في Firebase Storage |
| `likesCount` | Integer | عدد الإعجابات بالمنشور | |
| `commentsCount` | Integer | عدد التعليقات على المنشور | |
| `createdAt` | Timestamp | تاريخ ووقت إنشاء المنشور | |

## 4. التعليقات (Comments Subcollection)

ستكون هذه مجموعة فرعية (Subcollection) ضمن كل وثيقة منشور (Post Document).

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `commentId` | String | معرف التعليق الفريد | مفتاح الوثيقة (Document ID) |
| `userId` | String | معرف المستخدم الذي أضاف التعليق | مرجع لمجموعة Users |
| `text` | String | نص التعليق | |
| `createdAt` | Timestamp | تاريخ ووقت إضافة التعليق | |

## 5. الإعجابات (Likes Subcollection)

ستكون هذه مجموعة فرعية (Subcollection) ضمن كل وثيقة منشور (Post Document).

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `likeId` | String | معرف الإعجاب الفريد | مفتاح الوثيقة (Document ID) |
| `userId` | String | معرف المستخدم الذي أعجب بالمنشور | مرجع لمجموعة Users |
| `createdAt` | Timestamp | تاريخ ووقت الإعجاب | |

## 6. التقييمات (Ratings Subcollection)

ستكون هذه مجموعة فرعية (Subcollection) ضمن كل وثيقة حرفي (Worker Document).

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `ratingId` | String | معرف التقييم الفريد | مفتاح الوثيقة (Document ID) |
| `userId` | String | معرف المستخدم الذي قام بالتقييم | مرجع لمجموعة Users |
| `value` | Integer | قيمة التقييم (1-5 نجوم) | |
| `comment` | String | تعليق المستخدم على التقييم | اختياري |
| `createdAt` | Timestamp | تاريخ ووقت التقييم | |

## 7. الفئات (Categories Collection)

ستحتوي هذه المجموعة على الفئات المتاحة للحرفيين.

| الحقل (Field) | النوع (Type) | الوصف (Description) | ملاحظات (Notes) |
|---|---|---|---|
| `categoryId` | String | معرف الفئة الفريد | مفتاح الوثيقة (Document ID) |
| `name` | String | اسم الفئة (مثال: 'سباكة') | |
| `icon` | String | اسم الأيقونة أو رابطها | اختياري |
| `order` | Integer | ترتيب عرض الفئة | اختياري |

## 8. Firebase Storage

سيتم استخدام Firebase Storage لتخزين جميع الملفات الثنائية مثل صور الملفات الشخصية وصور الأعمال السابقة وصور المنشورات. سيتم تخزين روابط (URLs) هذه الصور في حقول الوثائق ذات الصلة في Firestore.
