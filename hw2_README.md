
# HW2 – Приклади порушення LSP (Liskov Substitution Principle)

## 🔹 Що таке LSP?

**LSP (Принцип підстановки Лісков):**  
Підклас повинен повністю замінювати базовий клас без зміни коректності роботи програми.

---

## ❌ 1. Bird – Penguin

### Поганий дизайн:

class Bird
{
    public virtual void Fly() { }
}

class Penguin : Bird
{
    public override void Fly()
    {
        throw new Exception("Can't fly");
    }
}

### Чому це порушення?
Код очікує, що будь-який Bird може літати.  
Penguin змінює контракт і викликає помилку.

### ✅ Рішення:
Розділити інтерфейси:

interface IBird { }

interface IFlyingBird : IBird
{
    void Fly();
}

---

## ❌ 2. File – ReadOnlyFile

### Поганий дизайн:

class File
{
    public virtual void Write(string data) { }
}

class ReadOnlyFile : File
{
    public override void Write(string data)
    {
        throw new Exception();
    }
}

### Чому це порушення?
Базовий клас дозволяє запис, підклас — ні.  
Порушується контракт та поліморфізм.

### ✅ Рішення:
Розділити відповідальність:

interface IReadOnlyFile { }

interface IWritableFile : IReadOnlyFile
{
    void Write(string data);
}

---

## ❌ 3. PaymentMethod – Cash

### Поганий дизайн:

abstract class PaymentMethod
{
    public abstract void ProcessOnlinePayment();
}

class Cash : PaymentMethod
{
    public override void ProcessOnlinePayment()
    {
        throw new Exception();
    }
}

### Чому це порушення?
Готівка не підтримує онлайн-оплату.  
Підклас не може коректно замінити базовий клас.

### ✅ Рішення:
Розділити абстракції:

interface IPaymentMethod { }

interface IOnlinePayment : IPaymentMethod
{
    void ProcessOnlinePayment();
}

---

## 🔎 Висновок

Порушення LSP призводить до:
- Runtime-помилок
- Порушення контрактів
- Зламаного поліморфізму

Щоб дотримуватись LSP, потрібно правильно проєктувати абстракції та розділяти інтерфейси відповідно до реальної поведінки об’єктів.
