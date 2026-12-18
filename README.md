Extends is used when a class inherits from another class. Implements is used when a class uses an interface and has to provide its methods.

Invoice is not a Product but both Book and Invoice can implement Printable because both can display information.

Because calculatePrice() is not defined in Printable, even if the actual object is a Book.

Java checks the actual object at runtime and uses its getDisplayText() method.

When I removed getDisplayText() from Invoice, I got an error because the class was missing the method required by Printable. I also got an error when I removed public.

I added Customer without changing DisplayService because Customer implements Printable, so the existing loop works with it too.

Output:

Java Programming | Base price: 45.0 | Author: John Smith | Final price: 40.5

Invoice: INV-1001 | Total: 75.0

OOP Explained | Base price: 30.0 | Author: Jane Murphy | Final price: 27.0

Customer: Alex Murphy | Email: alex@example.com

Process finished with exit code 0

The result was correct