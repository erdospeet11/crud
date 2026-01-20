docker-compose up -d

dotnet run

curl -X POST http://localhost:5115/api/products \
     -H "Content-Type: application/json" \
     -d '{"name": "Sample Product", "price": 19.99}'

curl http://localhost:5115/api/products