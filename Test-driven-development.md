# TDD - Test Driven Development

Test-driven development (TDD) proces u razvoju softvera koji se oslanja na ponavljanje jako kratkih ciklusa razvoja: zahtjevi sustava se pretvore u specifične testne scenarije, zatim se softver poboljša i proširi da zadovolji te nove zahtjeve (testove). U TDD-u se nikako ne smije dogoditi da se napiše nova funkcionalnost bez testova koji je potvrđuju.

## Ciklus u TDD-u

* **Dodaj test**

Svaka nova funkcionalnost započinje testom jer se na taj način programer fokusira na zahtjev koji treba ispuniti a ne na način kako ga ispuniti.

* **Pokreni sve testove i vidi je li novi test prolazi uspješno**

Na ovaj način se može vidjeti da prolaze svi testovi osim novog testa te da za novi test treba napraviti funkcionalnost.

* **Napiši kod**

U ovom stadiju bitno je napisati kod koji će zadovoljiti test. Taj kod ne mora biti savršeno napisan, mora biti dovoljan da testni scenarij bude zadovoljen.

* **Pokreni testove**

Na ovaj način se uvjeravamo da nova funkcionalnost radi dobro.

* **Refaktoriraj/izmjeni kod**

U ovoj fazi se kod optimizira i piše da radi najbolje što može, da je čitljiv i zadovoljava najbolje programerske prakse.

* **Opet pokreni testove**

Da se bude siguran da refaktoriranjem koda nije poremećena nova funkcionalnost softvera.



## Korisni savjeti za jUnit testiranje

#### Koristiti *AssertEquals* umjesto *AssertTrue* gdje god se to može
Zato što s AssertEquals odmah možemo vidjeti koju smo vrijednost očekivali, a koju smo dobili.

Npr. ako imamo:

    assertTrue(companies.size() == 1 && companies.contains(someCompany));

To je bolje napisati u dva retka:

    assertEquals(1, companies.size());
    assertTrue("There is no company with name " + someCompany.getName() + " stored", companies.contains(someCompany));

#### Testirati Exceptione
Dodati iznad testa: `@Test(expected = SomeKindOfException.class)`

### Testiranje kontrolera
Dovoljno je testirati odgovor kontrolera na određeni zahtjev. Npr. Napraviti poziv prema kontroleru, provjeriti je li status kod odgovarajući, te provjeriti podatke koje je kontroler vratio u JSON obliku.
Razred: `MockMvc`

Primjer: http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/test/web/servlet/MockMvc.html

Npr. POST /users

    mvc.perform(MockMvcRequestBuilders
                .post("/users")
                .content(content)
                .contentType(MediaType.APPLICATION_JSON))
                .andReturn().getResponse();