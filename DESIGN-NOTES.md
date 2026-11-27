Tutorial - 7

(a) Modularity - I applied the Dependency Inversion Principle by putting 
storage behind the ProductRepository interface 
(repository/ProductRepository.java), so ProductService depends only on that 
contract and all the storage code lives in InMemoryProductRepository.

(b) Testability - Now that ProductController and ProductService receive
their dependencies through their constructors into final fields instead of 
@Autowired fields, I can create them in a unit test with new 
ProductService(fakeRepository) and pass in a fake repository, which was not
possible in Tutorial 5 when Spring set the private fields by reflection.

(c) The swap test - If I moved it to a database, I would only add a new 
class such as JdbcProductRepository that implements ProductRepository, and 
ProductService and ProductController would not change at all, because the 
service depends on the interface, not on InMemoryProductRepository.