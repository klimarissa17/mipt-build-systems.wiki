## Task 2

### Task description: 

Есть проект -- https://github.com/akhtyamovpavel/PatternsCollection.
Необходимо сделать окружение разработчика, в котором этот проект запускается. Для этого необходимо установить необходимые пакеты + описать сценарий, как эти пакеты должны ставиться.

Необходимо написать необходимые действия для работоспособности всех бинарных файлов.

**Notes:**
Everything can be found in the Dockerfile.

### How to build: 

```
cd ddir
docker build . -t task2
docker run -it task2
```