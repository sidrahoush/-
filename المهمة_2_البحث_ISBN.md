# المهمة 2: الحصول على الكتب بناءً على ISBN
# النقاط: 2 نقاط
# النوع: مسار عام

## الوصف
تحتاج إلى إنشاء endpoint لاسترجاع كتاب واحد أو أكثر بناءً على رقم ISBN

## HTTP Method
GET

## المسار
/api/books/isbn/:isbn

## المتطلبات
- استخدام Async/Await أو Promises
- البحث في قاعدة البيانات باستخدام ISBN
- إرجاع الكتاب/الكتب المطابقة
- التعامل مع الحالة التي لا يوجد فيها كتاب بال ISBN المطلوب

## الكود المطلوب
```javascript
router.get('/books/isbn/:isbn', async (req, res) => {
  try {
    const { isbn } = req.params;
    
    // البحث عن الكتاب بـ ISBN
    const books = await Book.find({ isbn: isbn });
    
    if (books.length === 0) {
      return res.status(404).json({
        success: false,
        message: 'لم يتم العثور على كتاب بهذا ISBN'
      });
    }
    
    res.status(200).json({
      success: true,
      count: books.length,
      data: books
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'خطأ في البحث عن الكتاب',
      error: error.message
    });
  }
});
```

## الاختبار في Postman
-_method: GET
-URL: http://localhost:3000/api/books/isbn/123-456-789
-Headers: Content-Type: application/json
-Response: الكتاب/الكتب المطابقة أو رسالة عدم العثور