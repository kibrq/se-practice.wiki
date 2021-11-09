# Application description
## Models
В нашем приложении есть несколько базовых моделей. 

[`Symptom`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Symptom.java) - класс, описывающий симптом, у него есть название и id.

[`Disease`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Disease.java) - класс, описывающий болезнь. У болезни есть набор симптомов, id, и название.

[`DoctorType`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/DoctorType.java) - класс, описывающий типа доктора. Например: офтальмолог, невролог, и так далее. У типа есть id, название, и набор болезней, от которых лечит данный тип доктора.

[`Doctor`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/model/Doctor.java) - класс, описывающий конкретного доктора. У него есть тип, имя, занятость, и id.

## Repository
Класс [`Repository`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/repository/Repository.java) реализует хранение моделек. У него есть прозрачный набор методов, позволящий найти какие-то модели.

## Interaction
Есть класс [`Interaction`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/interaction/Interaction.java), который осущетсвляет взаимодействие с пользователем - спрашивает его о симптомах. Для создания, кроме потоков ввода и вывода данному классу нужна функция, которая преобразует симптом в вопрос. Например, функция может выглядеть следующим образом:
```java
var func = s -> "Do you have " + s.getName();
```

Также имеется функция, которая может принять сразу список симптомов и поочередно спроисть о них у пользователя.

## DiseaseDeterminantService

В данном классе определены некоторые методы помогающие при определении болезни по симптомам.

Метод [`measureProbabiliy`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L20) измеряет вероятность того, что возможна такая болезнь, при таких ответах на вопросы о симптомах. Точное значение не особо важно, но важны относительные значения. Например
```java
Disease flu = ...
Symptom sneezing = ...

measrueProbability(flu, Map.of(sneezing, Answer.DEFINETELY_YES)) > measureProbability(flu, Map.of(sneezing, Answer.IDK))
```

Метод [`sortByRelevance`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L43) Сортирует список болезней по вероятности их появления при таких ответах на вопросы о симптомах.

Метод [`diseasesSortedByRelevance`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DiseaseDeterminantService.java#L65) принимает на вход объекты `Interaction`, `Repository<Disease>`, `Repository<Symptom>` и с помощью них возвращает отсортированный список болезней по тому, как ответил пользователь на вопросы о симптомах.

## DoctorService

Метод [`getAllRelevantTypes`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L12) принимает на вход список докторов и болезнь, а возвращает отфильтрованный список тех докторов, которые могут помочь вылечить данную болезнь.

Метод [`getAllRelevantDoctors`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L18) принимает на вход список докторов и список типов докторов и возвращает список докторов, которые принадлежат одному из передынных типов докторов. 

Метод [`getLessBusynessDoctor`](https://github.com/kibrq/se-practice/blob/task-1/src/main/java/ru/hse/akinator/service/DoctorService.java#L22) принимает на вход болезнь и репозитрой докторов, а возвращает менее занятого доктора, который бы мог помочь с данной болзенью.


