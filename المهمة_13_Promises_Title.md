# المهمة 13: البحث حسب العنوان
# النقاط: 2 نقاط
# النوع: Node.js - Promises Pattern

## الوصف
تحتاج إلى إنشاء function تستخدم Promises Pattern للبحث عن الكتب باستخدام العنوان

## المتطلبات
- استخدام Promises Pattern
- البحث الجزئي في عنوان الكتاب
- إرجاع جميع الكتب المطابقة للعنوان
- التعامل مع عدم وجود كتب مطابقة

## الكود المطلوب
```javascript
// استخدام Promises Pattern للبحث بالعنوان
const searchBooksByTitlePromise = (title) => {
  return new Promise((resolve, reject) => {
    // التحقق من وجود العنوان
    if (!title) {
      reject({
        success: false,
        message: 'عنوان الكتاب مطلوب'
      });
      return;
    }
    
    // البحث الجزئي في قاعدة البيانات
    Book.find({ title: { $regex: title, $options: 'i' } })
      .then(books => {
        if (books.length === 0) {
          resolve({
            success: false,
            message: `لم يتم العثور على كتب بعنوان: ${title}`,
            count: 0,
            data: []
          });
        } else {
          // ترتيب النتائج حسب الصلة (العنوان الدقيق أولاً)
          const sortedBooks = books.sort((a, b) => {
            const aExact = a.title.toLowerCase() === title.toLowerCase() ? 1 : 0;
            const bExact = b.title.toLowerCase() === title.toLowerCase() ? 1 : 0;
            return bExact - aExact;
          });
          
          resolve({
            success: true,
            count: books.length,
            data: sortedBooks
          });
        }
      })
      .catch(error => {
        reject({
          success: false,
          message: 'خطأ في البحث عن كتب العنوان',
          error: error.message
        });
      });
  });
};

// استخدام الـ function في الـ route
router.get('/books-title-promise/:title', async (req, res) => {
  try {
    const { title } = req.params;
    const result = await searchBooksByTitlePromise(title);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال متقدم مع فلاتر إضافية
```javascript
// البحث مع فلاتر إضافية وتحليل النتائج
const searchBooksByTitleWithFilters = (title, filters = {}) => {
  return new Promise((resolve, reject) => {
    if (!title) {
      reject({
        success: false,
        message: 'عنوان الكتاب مطلوب'
      });
      return;
    }
    
    // بناء الاستعلام مع الفلاتر
    let query = { title: { $regex: title, $options: 'i' } };
    
    // إضافة الفلاتر الاختيارية
    if (filters.author) {
      query.author = { $regex: filters.author, $options: 'i' };
    }
    
    if (filters.genre) {
      query.genre = filters.genre;
    }
    
    if (filters.publicationYear) {
      if (filters.publicationYear.from && filters.publicationYear.to) {
        query.publicationYear = {
          $gte: filters.publicationYear.from,
          $lte: filters.publicationYear.to
        };
      } else if (filters.publicationYear.from) {
        query.publicationYear = { $gte: filters.publicationYear.from };
      } else if (filters.publicationYear.to) {
        query.publicationYear = { $lte: filters.publicationYear.to };
      }
    }
    
    if (filters.minRating) {
      query.rating = { $gte: filters.minRating };
    }
    
    // إضافة ترتيب
    const sortOptions = filters.sortBy || { relevance: -1 };
    
    Book.find(query)
      .sort(sortOptions)
      .then(books => {
        // تحليل النتائج
        const analysis = {
          totalBooks: books.length,
          exactMatches: books.filter(book => 
            book.title.toLowerCase() === title.toLowerCase()
          ).length,
          partialMatches: books.filter(book => 
            book.title.toLowerCase().includes(title.toLowerCase()) &&
            book.title.toLowerCase() !== title.toLowerCase()
          ).length,
          relevanceScore: 'calculated based on match type and position'
        };
        
        if (books.length === 0) {
          resolve({
            success: false,
            message: `لم يتم العثور على كتب بعنوان: ${title}`,
            count: 0,
            data: [],
            searchTips: [
              'تأكد من كتابة العنوان بشكل صحيح',
              'جرب البحث بكلمات مفتاحية أقل',
              'ابحث باللغة الإنجليزية إذا كان الكتاب مترجماً'
            ]
          });
        } else {
          resolve({
            success: true,
            count: books.length,
            analysis: analysis,
            data: books,
            searchMetadata: {
              searchQuery: title,
              appliedFilters: filters,
              timestamp: new Date()
            }
          });
        }
      })
      .catch(error => {
        reject({
          success: false,
          message: 'خطأ في البحث عن كتب العنوان',
          error: error.message
        });
      });
  });
};

// الـ route مع الفلاتر الاختيارية
router.get('/books-title-filters/:title', async (req, res) => {
  try {
    const { title } = req.params;
    const filters = {};
    
    // استخراج الفلاتر من Query Parameters
    if (req.query.author) filters.author = req.query.author;
    if (req.query.genre) filters.genre = req.query.genre;
    if (req.query.sortBy) filters.sortBy = req.query.sortBy;
    
    // فلتر السنة
    if (req.query.yearFrom || req.query.yearTo) {
      filters.publicationYear = {};
      if (req.query.yearFrom) filters.publicationYear.from = parseInt(req.query.yearFrom);
      if (req.query.yearTo) filters.publicationYear.to = parseInt(req.query.yearTo);
    }
    
    // فلتر التقييم
    if (req.query.minRating) {
      filters.minRating = parseFloat(req.query.minRating);
    }
    
    const result = await searchBooksByTitleWithFilters(title, filters);
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    res.status(500).json(error);
  }
});
```

## مثال باستخدام Async/Await محسن
```javascript
// النسخة المحسنة باستخدام Async/Await
const searchBooksByTitleAdvanced = async (title, options = {}) => {
  try {
    // التحقق من صحة البيانات
    if (!title || title.trim().length < 2) {
      throw new Error('عنوان الكتاب يجب أن يكون حرفين على الأقل');
    }
    
    const cleanTitle = title.trim();
    
    // بناء الاستعلام المتقدم
    let query = {
      $or: [
        // البحث الدقيق
        { title: { $regex: `^${cleanTitle}$`, $options: 'i' } },
        // البحث الجزئي في بداية العنوان
        { title: { $regex: `^${cleanTitle}`, $options: 'i' } },
        // البحث الجزئي في أي مكان في العنوان
        { title: { $regex: cleanTitle, $options: 'i' } }
      ]
    };
    
    // إضافة فلاتر إضافية
    if (options.author) {
      query.author = { $regex: options.author, $options: 'i' };
    }
    
    if (options.genre) {
      query.genre = options.genre;
    }
    
    // تحديد الترتيب
    const sortOptions = options.sortBy || [
      { title: { $regex: `^${cleanTitle}$`, $options: 'i' }: -1 }, // المطابقة الدقيقة أولاً
      { title: { $regex: `^${cleanTitle}`, $options: 'i' }: -1 },  // بداية العنوان
      { title: 1 } // أبجدي
    ];
    
    const books = await Book.find(query)
      .sort(sortOptions)
      .limit(options.limit || 50)
      .lean(); // للحصول على نتائج أسرع
    
    // حساب درجة الصلة لكل كتاب
    const booksWithRelevance = books.map(book => {
      let relevance = 0;
      const bookTitle = book.title.toLowerCase();
      const searchTitle = cleanTitle.toLowerCase();
      
      if (bookTitle === searchTitle) {
        relevance = 100; // مطابقة كاملة
      } else if (bookTitle.startsWith(searchTitle)) {
        relevance = 90; // بداية العنوان
      } else if (bookTitle.includes(searchTitle)) {
        relevance = 80; // موجود في العنوان
      }
      
      return {
        ...book,
        relevanceScore: relevance,
        matchType: bookTitle === searchTitle ? 'exact' : 
                  bookTitle.startsWith(searchTitle) ? 'prefix' : 'partial'
      };
    });
    
    // إحصائيات متقدمة
    const stats = {
      totalResults: booksWithRelevance.length,
      exactMatches: booksWithRelevance.filter(b => b.matchType === 'exact').length,
      prefixMatches: booksWithRelevance.filter(b => b.matchType === 'prefix').length,
      partialMatches: booksWithRelevance.filter(b => b.matchType === 'partial').length,
      averageRating: 0,
      uniqueAuthors: new Set(booksWithRelevance.map(b => b.author)).size
    };
    
    // حساب التقييم المتوسط
    const ratings = booksWithRelevance
      .map(book => book.rating)
      .filter(rating => rating !== undefined);
    
    if (ratings.length > 0) {
      stats.averageRating = parseFloat((ratings.reduce((a, b) => a + b, 0) / ratings.length).toFixed(2));
    }
    
    return {
      success: true,
      count: booksWithRelevance.length,
      statistics: stats,
      data: booksWithRelevance,
      searchInfo: {
        query: cleanTitle,
        appliedOptions: options,
        processingTime: Date.now(),
        hasMore: booksWithRelevance.length >= (options.limit || 50)
      }
    };
    
  } catch (error) {
    throw {
      success: false,
      message: 'خطأ في البحث عن كتب العنوان',
      error: error.message
    };
  }
};

// الـ route مع معالجة متقدمة
router.get('/books-title-advanced/:title', async (req, res) => {
  try {
    const startTime = Date.now();
    const { title } = req.params;
    
    // استخراج الخيارات من Query Parameters
    const options = {
      limit: req.query.limit ? parseInt(req.query.limit) : undefined,
      sortBy: req.query.sortBy ? req.query.sortBy : undefined,
      author: req.query.author || undefined,
      genre: req.query.genre || undefined
    };
    
    const result = await searchBooksByTitleAdvanced(title, options);
    
    // إضافة معلومات الأداء
    result.performance = {
      responseTime: `${Date.now() - startTime}ms`,
      serverTimestamp: new Date()
    };
    
    if (!result.success) {
      return res.status(404).json(result);
    }
    
    res.status(200).json(result);
  } catch (error) {
    console.error('خطأ في البحث المتقدم:', error);
    res.status(500).json(error);
  }
});
```

## مثال مع Fuzzy Search
```javascript
// البحث الضبابي (Fuzzy Search)
const fuzzySearchBooksByTitle = async (title) => {
  try {
    // تنظيف وتحضير النص للبحث الضبابي
    const searchTerms = title
      .toLowerCase()
      .split(' ')
      .filter(term => term.length > 1);
    
    if (searchTerms.length === 0) {
      throw new Error('يرجى إدخال نص صالح للبحث');
    }
    
    // بناء استعلام البحث الضبابي
    const fuzzyQueries = searchTerms.map(term => ({
      title: { 
        $regex: term, 
        $options: 'i' 
      }
    }));
    
    const books = await Book.find({
      $or: fuzzyQueries
    });
    
    // حساب درجة التشابه لكل كتاب
    const booksWithScore = books.map(book => {
      const bookTitle = book.title.toLowerCase();
      let score = 0;
      let matchedTerms = [];
      
      searchTerms.forEach(term => {
        if (bookTitle.includes(term)) {
          score += term.length; // كلمات أطول = نقاط أكثر
          matchedTerms.push(term);
        }
      });
      
      return {
        ...book.toObject(),
        similarityScore: score,
        matchedTerms: matchedTerms,
        matchPercentage: (score / searchTerms.reduce((a, b) => a + b.length, 0)) * 100
      };
    });
    
    // ترتيب حسب درجة التشابه
    booksWithScore.sort((a, b) => b.similarityScore - a.similarityScore);
    
    return {
      success: true,
      count: booksWithScore.length,
      searchStrategy: 'fuzzy_search',
      data: booksWithScore,
      searchMetadata: {
        originalQuery: title,
        processedTerms: searchTerms,
        totalTerms: searchTerms.length
      }
    };
    
  } catch (error) {
    throw error;
  }
};

// الـ route مع البحث الضبابي
router.get('/books-title-fuzzy/:title', async (req, res) => {
  try {
    const { title } = req.params;
    const result = await fuzzySearchBooksByTitle(title);
    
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
-URL: http://localhost:3000/api/books-title-promise/برمجة
-Headers: Content-Type: application/json
-Response: كتب تحتوي على "برمجة" في العنوان

### اختبار مع فلاتر:
-_method: GET
-URL: http://localhost:3000/api/books-title-filters/تعلم?author=أحمد&genre=تقنية&minRating=4
-Headers: Content-Type: application/json
-Response: كتب مطابقة مع الفلاتر المطبقة

### اختبار البحث المتقدم:
-_method: GET
-URL: http://localhost:3000/api/books-title-advanced/شبكات?limit=10&sortBy=rating
-Headers: Content-Type: application/json
-Response: كتب مع درجة الصلة وإحصائيات مفصلة

### اختبار البحث الضبابي:
-_method: GET
-URL: http://localhost:3000/api/books-title-fuzzy/برمجة الويب
-Headers: Content-Type: application/json
-Response: كتب مع درجة التشابه والكلمات المتطابقة