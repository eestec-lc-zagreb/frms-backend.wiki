Razred: `User.java`

    public class User {
        private long id;
        private String firstName;
        private String lastName;

        public User(long id, String firstName, String lastName) {
            this.id = id;
            this.firstName = firstName;
            this.lastName = lastName;
        }    
    }


Kontroler: `UserController.java`

    @RestController
    public class UserController {

        @RequestMapping(value = "/users/{id}", method = RequestMethod.GET)
        public User getUser(@PathVariable("id") Long id) {
            if (id != null) {
                throw new IllegalArgumentException("Id must not be null value");
            }        
            User user = userRepository.getUserById(id);
            return user;
        }
    }

Poziv: `GET /users/3`

Odgovor: `{"id": 3, "firstName": "Pero", "lastName": "Perić"}`

Primjetite da se objekt razreda `User` automatski pretvara u JSON. To Spring radi automatski jer smo koristili `@RestController` anotaciju.