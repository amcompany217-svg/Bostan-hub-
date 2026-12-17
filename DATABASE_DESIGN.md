# تصميم قاعدة البيانات (مسودة)

PostgreSQL + Prisma. تُنفَّذ تدريجيًا حسب المراحل عبر Migrations.

## المرحلة 2 (الحسابات)
- User: id, email (unique), passwordHash, role, status, createdAt, updatedAt, deletedAt
- UserProfile: userId (unique FK), fullName, avatarUrl
- AuditLog: id, actorId, action, entity, entityId, createdAt

الأدوار: VISITOR, RESIDENT, BUSINESS_OWNER, TEACHER, SELLER, MODERATOR, ADMIN
(الزائر غير مسجل فلا يُخزَّن؛ يبقى في المنطق فقط.)

## المرحلة 3 (الدليل)
- BusinessCategory: id, name, slug (unique)
- Business: id, ownerId FK, categoryId FK, name, description, address, lat, lng (اختياريان ولا يُملآن بالتخمين), phone (بموافقة), hours (JSON), status (PENDING/APPROVED/REJECTED/SUSPENDED), lastVerifiedAt, deletedAt
- BusinessImage, Review (unique userId+businessId), Favorite, Report
- ModerationQueue: entityType, entityId, status, reviewerId

## لاحقًا
News, NewsCategory, Comment, Teacher, EducationCenter, TransportRoute, TransportStop (مع sourceName وsourceDate إلزاميين), Product, ProductCategory, Notification, Announcement, ContactRequest, Permission.

## قواعد
- فهارس على الحقول المستخدمة في البحث والتصفية.
- Soft delete عبر deletedAt.
- ممنوع أي أمر يمسح بيانات المستخدمين (لا migrate reset على بيانات حقيقية).
- نسخ احتياطي قبل أي Migration على بيانات حقيقية.
