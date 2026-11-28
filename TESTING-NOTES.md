Tutorial - 8

(a) What you tested and why - DigitalProductTest checks the price rule and
the 0-20% discount rule at its exact boundaries (0, 0.20, -0.01 and 0.21),
and these boundary tests found a real bug because applyDiscount accepted any
rate until I added the range check. The ProductServiceTest covers the 
found and not-found paths of getProductById and deleteProduct. The 
InMemoryProductRepositoryTest checks save, findById and delete on the real 
repository.

(b) Why the repository is mocked in ProductServiceTest - In 
ProductServiceTest the ProductRepository is a Mockito mock passed in through
the constructor from Tutorial 7, so when a test fails it points at a
business rule in ProductService and not at how products are stored.

(c) What the coverage report showed, and what is still not tested - 
ProductService line coverage went from 44% to 100% after I added tests for
findByName, findCheaperThan and getAllSummaries, and 
InMemoryProductRepository went from 78% to 92%, but the controllers and 
GlobalExceptionHandler are still not tested.