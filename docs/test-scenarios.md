# Test Scenarios — REST Countries API

---

## 🇧🇷 Português

### Endpoint: GET /v3.1/name/brazil

**Cenários**

1. Validar que a API retorna status 200 para país válido  
2. Validar que o nome do país é retornado corretamente  
3. Validar que o campo "region" existe na resposta  
4. Validar que o campo "population" existe na resposta  

**Observações**

Testes implementados no Postman utilizando scripts em JavaScript com uso de variáveis de ambiente.

---

### Endpoint: GET /v3.1/region/europe

**Cenários**

1. Validar que a API retorna status 200 para região válida  
2. Validar que Portugal está presente na resposta  
3. Validar que o nome de Portugal em japonês está correto  
4. Validar que a resposta não está vazia  
5. Validar que todos os países pertencem à região "Europe"  
6. Validar que todos os países possuem campo "name"  
7. Validar que todos os países possuem população maior que zero  
8. Validar que todos os países possuem capital definida  

**Observações**

Validação realizada percorrendo a lista de países retornados utilizando iteração (forEach), garantindo consistência dos dados em todos os itens da resposta.

---

## 🇺🇸 English

### Endpoint: GET /v3.1/name/brazil

**Scenarios**

1. Validate that API returns status 200 for a valid country  
2. Validate that the country name is correctly returned  
3. Validate that the "region" field exists in the response  
4. Validate that the "population" field exists in the response  

**Notes**

Tests implemented in Postman using JavaScript scripts with environment variables.

---

### Endpoint: GET /v3.1/region/europe

**Scenarios**

1. Validate that API returns status 200 for a valid region  
2. Validate that Portugal is present in the response  
3. Validate that Portugal's name in Japanese is correct  
4. Validate that the response is not empty  
5. Validate that all countries belong to the "Europe" region  
6. Validate that all countries have a "name" field  
7. Validate that all countries have population greater than zero  
8. Validate that all countries have a defined capital  

**Notes**

Validation performed by iterating through the list of countries using a loop (forEach), ensuring data consistency across all items in the response.