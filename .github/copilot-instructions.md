# Zomato Microservices Workspace

- This is a small Node.js and Express microservices project.
- Keep the API gateway as a routing-only service.
- Keep PostgreSQL access limited to the user/order service.
- Keep MongoDB access limited to the restaurant service.
- Use RabbitMQ for order event communication through the `order_events` queue.
- Do not introduce Docker, Sequelize, payment, delivery, or notification services unless explicitly requested.
