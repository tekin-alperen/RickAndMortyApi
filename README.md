# RickAndMortyApi

Java API checks for the Rick and Morty API using REST Assured, TestNG, and Gson.

## Requirements

- A JDK supporting Java 14 source and target compatibility (configured in `pom.xml`).
- Maven available on your PATH.
- Internet access to download Maven dependencies and call `https://rickandmortyapi.com/api/`.

## Setup

```sh
git clone https://github.com/tekin-alperen/RickAndMortyApi.git
cd RickAndMortyApi
mvn compile
```

## Run the checks

Import `pom.xml` as a Maven project in an IDE with TestNG support. Open
`src/main/java/RickAndMortyTests.java` and run the class as a TestNG test.

The test class currently lives in `src/main/java`, rather than Maven's default
`src/test/java` test directory. Running `mvn test` alone does not automatically
discover these checks; use the IDE's TestNG runner with the current layout.

## Coverage

- Character 89 (Dale): HTTP 200 and expected name, status, species, type, gender,
  origin, and location.
- Character 999999: HTTP 404 for an unknown character.

`RickAndMortyAPI.java` contains the shared API request. `Character.java`,
`Origin.java`, and `Location.java` model the response data.

These checks call the live external service, so network availability and changes
to upstream data can affect their results.
