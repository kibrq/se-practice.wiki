## Models
There are several basic models in our application.

[`Symptom`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Symptom.java) - a class describing a symptom, it has a name and an id.

[`Disease`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Disease.java) - class describing the disease. A disease has a set of symptoms, an id, and a name.

[`DoctorType`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/DoctorType.java) - class describing the type of doctor. For example: an ophthalmologist, a neurologist, and so on. A type has an id, a name, and a set of diseases that a given type of doctor treats for.

[`Doctor`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Doctor.java) - a class describing a specific doctor. It has a type, name, occupancy, and id.

## Repository
Class [`Repository`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/repository/Repository.java) implements storage of models. It has a transparent set of methods that allows you to find some models.

## Interaction
There is an [`Interaction`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/interaction/Interaction.java), which interacts with the user - asks him about the symptoms. To create, in addition to the input and output streams, this class needs a function that converts a symptom into a question. For example, a function might look like this:
```java
var func = s -> "Do you have " + s.getName();
```

There is also a function that can take a list of symptoms at once and ask the user about them one by one.

## DiseaseDeterminantService

This class defines some methods to assist in identifying disease by symptoms.
Method [`measureProbabiliy`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L20) measures the likelihood that such a disease is possible, given such answers to questions about symptoms. The exact value is not very important, but the relative values ​​are important. For example
```java
Disease flu = ...
Symptom sneezing = ...

measrueProbability(flu, Map.of(sneezing, Answer.DEFINETELY_YES)) > measureProbability(flu, Map.of(sneezing, Answer.IDK))
```

The method [`sortByRelevance`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L43) sorts the list of diseases according to their likelihood of occurring with such responses to symptom questions.

The method [`diseasesSortedByRelevance`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L65) accepts objects `Interaction`,`Repository <Disease>`,`Repository <Symptom>`and returns a sorted list of diseases based on how the user answered questions about symptoms.

## DoctorService

The method [`getAllRelevantTypes`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L12) accepts a list of doctors and a disease as input, and returns a filtered list of those doctors who can help cure the given disease.

The method [`getAllRelevantDoctors`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L18) takes as input a list of doctors and a list of types of doctors and returns a list of doctors that belong to one of the leading types of doctors.

The method [`getLessBusynessDoctor`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L22) accepts a disease and a repository of doctors as input, and returns a less busy doctor who could help with this disease.

