# المهمة 12: البحث حسب المؤلف
# النقاط: 2 نقاط
# النوع: Node.js - Promises Pattern

## الوصف
تحتاج إلى إنشاء function تستخدم Promises Pattern للبحث عن الكتب باستخدام اسم المؤلف

## المتطلبات
- استخدام Promises Pattern
- البحث الجزئي في اسم المؤلف
- إرجاع جميع الكتب للمؤلف المحدد
- التعامل مع عدم وجود كتب للمؤلف

## الكود المطلوب
```javascript
// استخدام Promises Pattern للبحث بالمؤلف
const searchBooksByAuthorPromise = (authorName) => {
  return new Promise((resolve, reject) => {
    // التحقق من وجود اسم المؤلف
    if (!authorName) {
      reject({
        success: false,
        message: 'اسم المؤلف مطلوب'
      });
      return;
    }
    
    // البحث الجزئي في قاعدة البيانات
    Book.find({ author: { $regex: authorName, $options: 'i' } })
      .then(books => {
        if (books.length === 0) {
          resolve({
            success: false,
            message: `لم يتم العثور على كتب للمؤلف: ${authorName}`,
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
          message: 'خطأ في البحث عن كتب المؤلف',
          error: error.message
        });
      });
  });
};

// استخدام الـ function في الـ route
router.get('/books-author-promise/:author', async (req, res) => {
  try {
    const { author } = req.params;
    const result = await searchBooksByAuthorPromise(author);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال متقدم مع معالجة البيانات
```javascript
// البحث مع تجميع وتحليل النتائج
const searchBooksByAuthorWithAnalysis = (authorName) => {
  return searchBooksByAuthorPromise(authorName)
    .then(result => {
      if (!result.success) {
        return result;
      }
      
      // تحليل الكتب الموجودة
      const analysis = {
        totalBooks: result.data.length,
        averageRating: 0,
        genres: {},
        publicationYears: {},
        publishers: {}
      };
      
      // حساب التقييم المتوسط
      const ratings = result.data
        .map(book => book.rating)
        .filter(rating => rating !== undefined);
      
      if (ratings.length > 0) {
        analysis.averageRating = (ratings.reduce((a, b) => a + b, 0) / ratings.length).toFixed(2);
      }
      
      // تجميع البيانات حسب الأنواع
      result.data.forEach(book => {
        if (book.genre) {
          analysis.genres[book.genre] = (analysis.genres[book.genre] || 0) + 1;
        }
        
        if (book.publicationYear) {
          const decade = Math.floor(book.publicationYear / 10) * 10;
          analysis.publicationYears[decade] = (analysis.publicationYears[decade] || 0) + 1;
        }
        
        if (book.publisher) {
          analysis.publishers[book.publisher] = (analysis.publishers[book.publisher] || 0) + 1;
        }
      });
      
      return {
        ...result,
        analysis: analysis,
        searchQuery: authorName,
        searchTimestamp: new Date()
      };
    });
};

// الـ route مع التحليل
router.get('/books-author-analysis/:author', async (req, res) => {
  try {
    const { author } = req.params;
    const result = await searchBooksByAuthorWithAnalysis(author);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال باستخدام Async/Await
```javascript
// النسخة المحسنة باستخدام Async/Await
const searchBooksByAuthorAsync = async (authorName) => {
  try {
    // التحقق من صحة البيانات
    if (!authorName || authorName.trim().length < 2) {
      throw new Error('اسم المؤلف يجب أن يكون حرفين على الأقل');
    }
    
    const cleanAuthorName = authorName.trim();
    
    // البحث في قاعدة البيانات
    const books = await Book.find({
      author: { $regex: cleanAuthorName, $options: 'i' }
    }).sort({ title: 1 }); // ترتيب أبجدي
    
    // تحليل النتائج
    if (books.length === 0) {
      return {
        success: false,
        message: `لم يتم العثور على كتب للمؤلف: ${cleanAuthorName}`,
        count: 0,
        data: []
      };
    }
    
    // إحصائيات إضافية
    const stats = {
      totalBooks: books.length,
      uniqueTitles: new Set(books.map(book => book.title)).size,
      dateRange: {
        earliest: Math.min(...books.map(book => book.publicationYear || 0)),
        latest: Math.max(...books.map(book => book.publicationYear || 0))
      }
    };
    
    return {
      success: true,
      count: books.length,
      statistics: stats,
      data: books,
      searchParams: {
        author: cleanAuthorName,
        searchType: 'partial_match',
        timestamp: new Date()
      }
    };
    
  } catch (error) {
    throw {
      success: false,
      message: 'خطأ في البحث عن كتب المؤلف',
      error: error.message
    };
  }
};

// الـ route مع معالجة الأخطاء المحسنة
router.get('/books-author-async/:author', async (req, res) => {
  try {
    const { author } = req.params;
    const result = await searchBooksByAuthorAsync(author);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    console.error('خطأ في البحث بالمؤلف:', error);
    res.status(500).json(error);
  }
});
```

## مثال متقدم مع Search Suggestions
```javascript
// البحث مع اقتراحات مشابهة
const searchBooksByAuthorWithSuggestions = async (authorName) => {
  try {
    const primaryResult = await searchBooksByAuthorAsync(authorName);
    
    if (primaryResult.success && primaryResult.count > 0) {
      return primaryResult;
    }
    
    // البحث عن اقتراحات مشابهة
    const allAuthors = await Book.find().select('author').distinct('author');
    const suggestions = allAuthors
      .filter(author => 
        author && 
        author.toLowerCase().includes(authorName.toLowerCase()) &&
        author.toLowerCase() !== authorName.toLowerCase()
      )
      .slice(0, 5);
    
    return {
      ...primaryResult,
      suggestions: suggestions.length > 0 ? suggestions : null,
      searchTips: {
        tryExactMatch: `ابحث عن "${authorName}" بدون مسافات إضافية`,
        partialMatch: `ابحث عن جزء من اسم المؤلف`,
        alternativeSpelling: 'جرب تهجئة مختلفة'
      }
    };
    
  } catch (error) {
    throw error;
  }
};

// الـ route مع الاقتراحات
router.get('/books-author-suggestions/:author', async (req, res) => {
  try {
    const { author } = req.params;
    const result = await searchBooksByAuthorWithSuggestions(author);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## الاختبار في Postman
### اختبار البحث الأساسي:
-_method: GET
-URL: http://localhost:3000/api/books-author-promise/أحمد
-Headers: Content-Type: application/json
-Response: كتب المؤلف المطلوب

### اختبار مع التحليل:
-_method: GET
-URL: http://localhost:3000/api/books-author-analysis/توفيق
-Headers: Content-Type: application/json
-Response: كتب المؤلف مع تحليل البيانات

### اختبار مع Async/Await:
-_method: GET
-URL: http://localhost:3000/api/books-author-async/خالد
-Headers: Content-Type: application/json
-Response: كتب المؤلف مع إحصائيات مفصلة

### اختبار مع الاقتراحات:
-_method: GET
-URL: http://localhost:3000/api/books-author-suggestions/أح
-Headers: Content-Type: application/json
-Response: كتب المؤلف مع اقتراحات مشابهة