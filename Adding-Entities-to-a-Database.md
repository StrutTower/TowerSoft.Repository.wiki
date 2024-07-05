

```csharp
public class HomeController {
    private readonly UnitOfWork;

    public HomeController(UnitOfWork uow) {
        this.uow = uow;
    }

    public IActionResult Index() {
        Person newPerson = new() {
            DisplayName = "Fred Jackson"
            CreatedOn = DateTime.Now,
            DateOfBirth = new DateTime(1985, 5, 23),
            IsActive = true
        };

        uow.GetRepo<PersonRepository>().Add(newPerson);
    }
}
```