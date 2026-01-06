# oddball-code-challenge-repo-1767718297840-sampson-backend-java-engineer

# Coding Challenge

## Problem Description
Hello Bryce, this challenge is designed for the position of Backend Java Engineer. As this is a senior level position, you are expected to demonstrate your proficiency in building RESTful APIs using Java, Spring Boot, Hibernate, and Docker. The goal is to create a simple task management application that allows users to create, read, update, and delete tasks.

## Requirements
1. Implement a RESTful API for managing tasks.
2. Each task should have the following attributes: id (UUID), title (String), description (String), status (String), and createdDate (LocalDateTime).
3. Store the tasks in an in-memory database using Hibernate.
4. The API should support the following endpoints:
   - `POST /tasks`: Create a new task.
   - `GET /tasks`: Retrieve all tasks.
   - `GET /tasks/{id}`: Retrieve a task by ID.
   - `PUT /tasks/{id}`: Update a task by ID.
   - `DELETE /tasks/{id}`: Delete a task by ID.
5. Containerize the application using Docker and provide a Dockerfile.

## Technical Specifications  
- Use Java 11 or higher.
- Use Spring Boot 2.5 or higher.
- Use Hibernate for ORM.
- Use an in-memory database (H2).
- Ensure that your application is well-structured and follows best practices.
- Code should be clean and maintainable.

## Starter Files

### File 1: Task.java
```java
package com.example.taskmanager.model;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.UUID;

@Entity
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private UUID id;
    private String title;
    private String description;
    private String status;
    private LocalDateTime createdDate;

    public Task() {
        this.createdDate = LocalDateTime.now();
    }

    // Getters and Setters

    public UUID getId() {
        return id;
    }

    public void setId(UUID id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public LocalDateTime getCreatedDate() {
        return createdDate;
    }
}
```

### File 2: TaskController.java  
```java
package com.example.taskmanager.controller;

import com.example.taskmanager.model.Task;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/tasks")
public class TaskController {
    
    @Autowired
    private TaskRepository taskRepository;

    @PostMapping
    public Task createTask(@RequestBody Task task) {
        return taskRepository.save(task);
    }

    @GetMapping
    public List<Task> getAllTasks() {
        return taskRepository.findAll();
    }

    @GetMapping("/{id}")
    public Optional<Task> getTaskById(@PathVariable String id) {
        return taskRepository.findById(UUID.fromString(id));
    }

    @PutMapping("/{id}")
    public Task updateTask(@PathVariable String id, @RequestBody Task task) {
        task.setId(UUID.fromString(id));
        return taskRepository.save(task);
    }

    @DeleteMapping("/{id}")
    public void deleteTask(@PathVariable String id) {
        taskRepository.deleteById(UUID.fromString(id));
    }
}
```

### File 3: application.properties
```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
```

## Sample Data (if applicable)
```json
[
    {
        "title": "Task 1",
        "description": "Description for task 1",
        "status": "OPEN"
    },
    {
        "title": "Task 2",
        "description": "Description for task 2",
        "status": "IN_PROGRESS"
    }
]
```

## Evaluation Criteria
- Correctness of the API implementation.
- Quality of code and adherence to best practices.
- Proper handling of edge cases.
- Effective use of Spring Boot and Hibernate features.
- Docker containerization.

## Submission Instructions
Please submit your code as a zip file containing all the necessary files and a README.md file that explains how to run your application, including Docker commands. The code should be executable and meet the requirements outlined above. 

Good luck, Bryce!