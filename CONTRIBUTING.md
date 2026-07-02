# مشارکت در ModernWMS فارسی

ما دوست‌داریم شما در بهبود این پروژه مشارکت کنید! 🎉

## 📋 شیوه مشارکت

### 1. Fork کردن مخزن

```bash
# رفتن به صفحه مخزن
https://github.com/Aminmoeini/ModernWMS-Farsi

# کلیک بر روی دکمه Fork
```

### 2. Clone کردن Fork شده

```bash
git clone https://github.com/YOUR_USERNAME/ModernWMS-Farsi.git
cd ModernWMS-Farsi
git remote add upstream https://github.com/Aminmoeini/ModernWMS-Farsi.git
```

### 3. ایجاد Branch جدید

```bash
# برای ویژگی جدید
git checkout -b feature/فیچر-جدید

# برای رفع باگ
git checkout -b fix/نام-مسئله

# برای بهبود‌های مختلف
git checkout -b improvement/توضیح
```

### 4. تغییرات را انجام دهید

```bash
# ویرایش فایل‌ها
# ...

# Commit تغییرات
git add .
git commit -m "توضیح فارسی تغییرات"
```

### 5. Pull Request ارسال کنید

```bash
# Push به fork شده
git push origin feature/فیچر-جدید

# سپس رفتن به مخزن و کلیک بر "Create Pull Request"
```

---

## 🐛 گزارش باگ

اگر باگی پیدا کردید:

1. بررسی کنید که باگ قبلاً [گزارش شده](https://github.com/Aminmoeini/ModernWMS-Farsi/issues)

2. اگر نه، Issue جدید ایجاد کنید:

```markdown
## توضیح مسئله
[توضیح واضح مسئله]

## مراحل بازتولید
1. [مرحله 1]
2. [مرحله 2]
3. [...]

## رفتار مورد انتظار
[چه رفتاری انتظار می‌رود]

## رفتار واقعی
[چه رفتاری دیده می‌شود]

## محیط
- OS: [Windows/Mac/Linux]
- Browser: [Chrome/Firefox/...]
- Version: [1.0.0]
```

---

## ✨ درخواست ویژگی

برای درخواست ویژگی جدید:

1. Issue جدید با عنوان `[درخواست] نام ویژگی`

2. توضیح دهید:
   - چه مشکلی را حل می‌کند
   - اینکه چگونه باید کار کند
   - نمونه استفاده

---

## 📖 استانداردهای کد

### TypeScript/Vue

```typescript
// ✅ خوب
const getUserById = async (id: number): Promise<User> => {
  try {
    const response = await api.get(`/users/${id}`);
    return response.data;
  } catch (error) {
    console.error('خطا در دریافت کاربر:', error);
    throw error;
  }
};

// ❌ بد
const get = (id) => {
  return api.get('/users/' + id);
};
```

### C# / Backend

```csharp
// ✅ خوب
public async Task<ProductDto> GetProductByIdAsync(int productId)
{
    var product = await _repository.GetByIdAsync(productId);
    if (product == null)
        throw new NotFoundException("محصول ی��فت نشد");
    
    return _mapper.Map<ProductDto>(product);
}

// ❌ بد
public ProductDto GetProduct(int id)
{
    var p = _repo.Get(id);
    return new ProductDto { Id = p.Id, Name = p.Name };
}
```

### تعریف‌های نام‌گذاری

```
# متغیرها
- camelCase برای TypeScript/JavaScript
- PascalCase برای C# public members
- _privateField برای private fields

# توابع/متدها
- فعل + عملیات: getUserById, createProduct
- بولی: isActive, hasPermission

# فایل‌ها
- kebab-case برای Vue components: user-profile.vue
- PascalCase برای C# classes: UserService.cs

# کلاس‌ها
- PascalCase: Product, Warehouse, InventoryService
```

---

## 🧪 نوشتن تست

### تست Frontend

```typescript
// src/components/__tests__/ProductList.spec.ts
import { describe, it, expect } from 'vitest';
import { mount } from '@vue/test-utils';
import ProductList from '../ProductList.vue';

describe('ProductList', () => {
  it('نمایش لیست محصولات', () => {
    const wrapper = mount(ProductList, {
      props: {
        products: [
          { id: 1, name: 'محصول 1' },
          { id: 2, name: 'محصول 2' }
        ]
      }
    });
    
    expect(wrapper.findAll('.product-item')).toHaveLength(2);
  });
});
```

### تست Backend

```csharp
// Tests/ProductServiceTests.cs
[TestClass]
public class ProductServiceTests
{
    [TestMethod]
    public async Task CreateProduct_ShouldReturnNewProduct()
    {
        // Arrange
        var service = new ProductService(_repository);
        var dto = new CreateProductDto { Name = "محصول جدید" };
        
        // Act
        var result = await service.CreateAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("محصول جدید", result.Name);
    }
}
```

---

## 📝 Commit Message

استفاده از این فرمت:

```
[نوع] توضیح فارسی

مثال‌ها:
- [feat] افزودن صفحه گزارش موجودی
- [fix] رفع باگ لاگین
- [docs] بروزرسانی مستندات
- [style] بهبود ظاهر UI
- [refactor] بهبود کد
- [test] افزودن تست‌های جدید
```

---

## 🔄 Pull Request Checklist

قبل از ارسال PR:

- [ ] کد فارسی‌سازی شده
- [ ] تست‌ها اضافه شده‌اند
- [ ] مستندات بروزرسانی شده
- [ ] هیچ conflict با main نیست
- [ ] از ESLint / StyleCop عبور کرد
- [ ] PR توضیح خوبی دارد

---

## 🎓 منابع یادگیری

- [Vue 3 Docs](https://vuejs.org/)
- [.NET Documentation](https://docs.microsoft.com/dotnet/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Git Tutorial](https://git-scm.com/doc)

---

## ❓ سوالاتی دارید؟

- ایمیل: support@modernwms.ir
- Discussions: [GitHub Discussions](https://github.com/Aminmoeini/ModernWMS-Farsi/discussions)

---

**از مشارکت شما متشکریم!** ❤️

آخرین بروزرسانی: 1402/10/11
