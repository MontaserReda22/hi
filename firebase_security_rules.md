# قواعد أمان Firebase لتطبيق شغلني

تحدد قواعد أمان Firebase (Firebase Security Rules) كيفية الوصول إلى بياناتك في Cloud Firestore و Cloud Storage. تضمن هذه القواعد أن المستخدمين المصرح لهم فقط يمكنهم قراءة أو كتابة البيانات، مما يحمي تطبيقك من الوصول غير المصرح به.

## 1. قواعد Cloud Firestore

تسمح هذه القواعد بالوصول للقراءة والكتابة بناءً على مصادقة المستخدم وصلاحياته.

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // قواعد عامة: السماح بالقراءة فقط للمستخدمين المصادق عليهم
    match /{document=**} {
      allow read: if request.auth != null;
    }

    // مجموعة المستخدمين (users)
    match /users/{userId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.auth.uid == userId;
      allow update, delete: if request.auth != null && request.auth.uid == userId;
    }

    // مجموعة الحرفيين (workers)
    match /workers/{workerId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
      allow update: if request.auth != null && request.resource.data.userId == request.auth.uid;
      allow delete: if request.auth != null && request.resource.data.userId == request.auth.uid;

      // المجموعات الفرعية للتقييمات (ratings)
      match /ratings/{ratingId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
        allow update, delete: if request.auth != null && request.resource.data.userId == request.auth.uid;
      }
    }

    // مجموعة المنشورات (posts)
    match /posts/{postId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.workerId == request.auth.uid; // يجب أن يكون workerId هو uid للحرفي الذي ينشر
      allow update: if request.auth != null && request.resource.data.workerId == request.auth.uid;
      allow delete: if request.auth != null && request.resource.data.workerId == request.auth.uid;

      // المجموعات الفرعية للإعجابات (likes)
      match /likes/{likeId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
        allow delete: if request.auth != null && request.resource.data.userId == request.auth.uid;
      }

      // المجموعات الفرعية للتعليقات (comments)
      match /comments/{commentId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
        allow update, delete: if request.auth != null && request.resource.data.userId == request.auth.uid;
      }
    }

    // مجموعة الفئات (categories)
    match /categories/{categoryId} {
      allow read: if request.auth != null;
      allow create, update, delete: if false; // الفئات يتم إدارتها بواسطة المسؤول فقط
    }
  }
}
```

## 2. قواعد Cloud Storage

تسمح هذه القواعد برفع وقراءة الصور بناءً على مصادقة المستخدم.

```firestore
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // السماح بالقراءة فقط للمستخدمين المصادق عليهم
    match /{allPaths=**} {
      allow read: if request.auth != null;
    }

    // السماح برفع الصور إلى مجلدات محددة بواسطة المستخدمين المصادق عليهم
    match /profile_images/{userId}/{fileName} {
      allow write: if request.auth != null && request.auth.uid == userId;
    }

    match /posts/{postId}/{fileName} {
      allow write: if request.auth != null; // يمكن لأي مستخدم مصادق عليه رفع صور للمنشورات
    }

    match /previous_work_images/{workerId}/{fileName} {
      allow write: if request.auth != null && request.auth.uid == workerId; // يجب أن يكون workerId هو uid للحرفي
    }
  }
}
```

## 3. ملاحظات هامة

*   **المصادقة (Authentication)**: تفترض هذه القواعد أن المستخدمين سيتم مصادقتهم باستخدام Firebase Authentication. `request.auth` يحتوي على معلومات المستخدم المصادق عليه.
*   **معرف المستخدم (UID)**: يتم استخدام `request.auth.uid` للتحقق من أن المستخدم يقرأ أو يكتب بياناته الخاصة.
*   **المرجعيات (References)**: في قواعد Firestore، يتم استخدام `request.resource.data.userId` أو `request.resource.data.workerId` للتحقق من ملكية البيانات عند الإنشاء أو التحديث.
*   **تخصيص الصلاحيات**: يمكن تعديل هذه القواعد لتناسب متطلبات صلاحيات أكثر تعقيدًا، مثل السماح للمسؤولين فقط بتعديل الفئات أو حذف المنشورات.
*   **الاختبار**: من الضروري اختبار هذه القواعد جيدًا في بيئة تطوير Firebase لضمان عملها بالشكل المطلوب قبل النشر في بيئة الإنتاج.
