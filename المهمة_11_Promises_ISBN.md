# المهمة 11: البحث عن طريق ISBN - استخدام الوعود
# النقاط: 2 نقاط
# النوع: Node.js - Promises Pattern

## الوصف
تحتاج إلى إنشاء function تستخدم Promises Pattern للبحث عن الكتب باستخدام ISBN

## المتطلبات
- استخدام Promises Pattern
- التعامل مع حالات النجاح والخطأ
- استخدام Axios مع promises
- استخدام نفس المنطق مع `/api/books/isbn/:isbn` endpoint

## الكود المطلوب
```javascript
// استخدام Promises Pattern
const searchBooksByISBNPromise = (isbn) => {
  return new Promise((resolve, reject) => {
    // التحقق من وجود ISBN
    if (!isbn) {
      reject({
        success: false,
        message: 'رقم ISBN مطلوب'
      });
      return;
    }
    
    // البحث في قاعدة البيانات
    Book.find({ isbn: isbn })
      .then(books => {
        if (books.length === 0) {
          resolve({
            success: false,
            message: 'لم يتم العثور على كتاب بهذا ISBN',
            count: 0,
            data: []
          });
        } else {
          resolve({
            success: true,
            count: books.length,
            data: books
          });
        }
      })
      .catch(error => {
        reject({
          success: false,
          message: 'خطأ في البحث عن الكتاب',
          error: error.message
        });
      });
  });
};

// استخدام الـ function في الـ route
router.get('/books-isbn-promise/:isbn', async (req, res) => {
  try {
    const { isbn } = req.params;
    const result = await searchBooksByISBNPromise(isbn);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال باستخدام Axios مع Promises
```javascript
// استخدام Axios مع Promises للبحث في API خارجي
const searchExternalISBNPromise = (isbn) => {
  return axios.get(`https://openlibrary.org/api/books?bibkeys=ISBN:${isbn}&format=json&jscmd=data`)
    .then(response => {
      const bookData = response.data[`ISBN:${isbn}`];
      
      if (!bookData) {
        return Promise.reject({
          success: false,
          message: 'لم يتم العثور على كتاب بهذا ISBN في الـ API الخارجي'
        });
      }
      
      return {
        success: true,
        data: {
          title: bookData.title,
          authors: bookData.authors?.map(author => author.name) || [],
          publish_date: bookData.publish_date,
          cover: bookData.cover?.medium,
          url: bookData.url
        }
      };
    })
    .catch(error => {
      if (error.response?.status === 404) {
        return Promise.reject({
          success: false,
          message: 'لم يتم العثور على الكتاب',
          count: 0,
          data: []
        });
      }
      
      return Promise.reject({
        success: false,
        message: 'خطأ في الاتصال بالـ API الخارجي',
        error: error.message
      });
    });
};

// معالجة الجمع بين قاعدة البيانات المحلية والـ API الخارجي
const searchISBNWithFallback = (isbn) => {
  // البحث في قاعدة البيانات المحلية أولاً
  return searchBooksByISBNPromise(isbn)
    .then(localResult => {
      if (localResult.success && localResult.data.length > 0) {
        // تم العثور على الكتاب محلياً
        return localResult;
      }
      
      // لم يتم العثور عليه محلياً، البحث في الـ API الخارجي
      return searchExternalISBNPromise(isbn)
        .then(externalResult => ({
          success: true,
          source: 'external',
          count: 1,
          data: [externalResult.data]
        }))
        .catch(() => {
          // لم يتم العثور عليه في أي مكان
          return {
            success: false,
            message: 'لم يتم العثور على الكتاب محلياً أو خارجياً',
            count: 0,
            data: []
          };
        });
    })
    .catch(error => error);
};

// الـ route مع معالجة الـ fallback
router.get('/books-isbn-fallback/:isbn', async (req, res) => {
  try {
    const { isbn } = req.params;
    const result = await searchISBNWithFallback(isbn);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال متقدم مع معالجة الأخطاء المتقدمة
```javascript
// Promises متقدم مع Timeout وإعادة المحاولة
const searchBooksWithRetry = (isbn, maxRetries = 3) => {
  const searchPromise = () => {
    return new Promise((resolve, reject) => {
      // محاكاة التأخير العشوائي
      const delay = Math.random() * 2000;
      setTimeout(() => {
        if (Math.random() > 0.3) { // محاكاة نجاح 70% من الوقت
          Book.find({ isbn: isbn })
            .then(books => resolve({
              success: true,
              count: books.length,
              data: books,
              searchTime: new Date()
            }))
            .catch(error => reject(error));
        } else {
          reject(new Error('خطأ مؤقت في الشبكة'));
        }
      }, delay);
    });
  };
  
  // إعادة المحاولة
  return searchPromise()
    .catch(error => {
      if (maxRetries > 1) {
        console.log(`فشل المحاولة، والمحاولات المتبقية: ${maxRetries - 1}`);
        return searchBooksWithRetry(isbn, maxRetries - 1);
      }
      throw error;
    });
};

// الـ route مع Timeout
router.get('/books-isbn-retry/:isbn', async (req, res) => {
  try {
    const { isbn } = req.params;
    
    // إضافة Timeout للمهمة
    const result = await Promise.race([
      searchBooksWithRetry(isbn, 3),
      new Promise((_, reject) => 
        setTimeout(() => reject(new Error('انتهت مهلة الانتظار')), 5000)
      )
    ]);
    
    res.status(200).json(result);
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
### اختبار البحث الأساسي:
-_method: GET
-URL: http://localhost:3000/api/books-isbn-promise/123-456-789
-Headers: Content-Type: application/json
-Response: الكتاب/الكتب المطابقة

### اختبار مع Fallback للـ API الخارجي:
-_method: GET
-URL: http://localhost:3000/api/books-isbn-fallback/9780140449136
-Headers: Content-Type: application/json
-Response: بيانات الكتاب من المحلي أو الـ API الخارجي

### اختبار مع إعادة المحاولة:
-_method: GET
-URL: http://localhost:3000/api/books-isbn-retry/123-456-789
-Headers: Content-Type: application/json
-Response: نتائج مع معلومات البحث وإعادة المحاولة