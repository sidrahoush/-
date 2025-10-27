# المهمة 10: الحصول على جميع الكتب - استخدام وظيفة رد الاتصال غير المتزامن
# النقاط: 2 نقاط
# النوع: Node.js - Callback Function

## الوصف
تحتاج إلى إنشاء function تستخدم Callback Pattern لجلب جميع الكتب من قاعدة البيانات

## المتطلبات
- استخدام Callback Pattern
- التعامل مع الأخطاء والأداء الناجح
- استخدام نفس المنطق مع `/api/books` endpoint

## الكود المطلوب
```javascript
// استخدام Callback Pattern
const getAllBooksCallback = (callback) => {
  // التحقق من وجود callback function
  if (typeof callback !== 'function') {
    throw new Error('Callback function is required');
  }
  
  // استخدام try-catch للتعامل مع الأخطاء
  try {
    // محاكاة قاعدة البيانات (استبدلها بـ MongoDB/Mongoose أو PostgreSQL query)
    Book.find((err, books) => {
      if (err) {
        // في حالة وجود خطأ
        callback({
          success: false,
          message: 'خطأ في استرجاع الكتب',
          error: err.message
        }, null);
      } else {
        // في حالة النجاح
        callback(null, {
          success: true,
          count: books.length,
          data: books
        });
      }
    });
  } catch (error) {
    // في حالة حدوث خطأ في العملية
    callback({
      success: false,
      message: 'خطأ غير متوقع',
      error: error.message
    }, null);
  }
};

// استخدام الـ function في الـ route
router.get('/books-callback', (req, res) => {
  getAllBooksCallback((err, result) => {
    if (err) {
      res.status(500).json(err);
    } else {
      res.status(200).json(result);
    }
  });
});
```

## مثال باستخدام Axios مع Callback
```javascript
// استخدام Axios مع Callback لجلب بيانات خارجية
const getExternalBooks = (callback) => {
  if (typeof callback !== 'function') {
    throw new Error('Callback function is required');
  }
  
  axios.get('https://openlibrary.org/subjects/love.json')
    .then(response => {
      callback(null, {
        success: true,
        count: response.data.works.length,
        data: response.data.works
      });
    })
    .catch(error => {
      callback({
        success: false,
        message: 'خطأ في جلب البيانات الخارجية',
        error: error.message
      }, null);
    });
};

// استخدام الـ function
router.get('/external-books', (req, res) => {
  getExternalBooks((err, result) => {
    if (err) {
      res.status(500).json(err);
    } else {
      res.status(200).json(result);
    }
  });
});
```

## مثال أكثر تقدماً مع Progress Callback
```javascript
// Callback مع متتبع التقدم
const getAllBooksWithProgress = (progressCallback, completionCallback) => {
  // إرسال تقدم أولي
  progressCallback(0, 'بدء استرجاع الكتب...');
  
  Book.find((err, books) => {
    if (err) {
      progressCallback(100, 'خطأ في استرجاع الكتب');
      completionCallback({
        success: false,
        message: 'خطأ في استرجاع الكتب',
        error: err.message
      }, null);
    } else {
      progressCallback(75, 'معالجة البيانات...');
      
      // محاكاة معالجة إضافية
      setTimeout(() => {
        progressCallback(100, 'تم استرجاع الكتب بنجاح');
        completionCallback(null, {
          success: true,
          count: books.length,
          data: books
        });
      }, 1000);
    }
  });
};

// الاستخدام
router.get('/books-progress', (req, res) => {
  const progressUpdates = [];
  
  getAllBooksWithProgress(
    (progress, message) => {
      progressUpdates.push({ progress, message });
      console.log(`Progress: ${progress}% - ${message}`);
    },
    (err, result) => {
      if (err) {
        res.status(500).json({ ...err, progress: progressUpdates });
      } else {
        res.status(200).json({ ...result, progress: progressUpdates });
      }
    }
  );
});
```

## الاختبار في Postman
### اختبار Route الأساسي:
-_method: GET
-URL: http://localhost:3000/api/books-callback
-Headers: Content-Type: application/json
-Response: قائمة بجميع الكتب

### اختبار البيانات الخارجية:
-_method: GET
-URL: http://localhost:3000/api/external-books
-Headers: Content-Type: application/json
-Response: قائمة بالكتب من API خارجي

### اختبار مع Progress:
-_method: GET
-URL: http://localhost:3000/api/books-progress
-Headers: Content-Type: application/json
-Response: قائمة بالكتب مع تقدم العملية