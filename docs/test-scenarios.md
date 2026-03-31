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

Testes implementados no Postman utilizando scripts em JavaScript.

---

### Endpoint: GET /v3.1/region/europe

**Cenários**

1. Validar que a API retorna status 200 para região válida  
2. Validar que Portugal está presente na resposta  
3. Validar que o nome de Portugal em japonês está correto  

**Observações**

Validação realizada percorrendo a lista de países retornados e buscando um item específico (Portugal).

---

## 🇺🇸 English

### Endpoint: GET /v3.1/name/brazil

**Scenarios**

1. Validate that API returns status 200 for a valid country  
2. Validate that the country name is correctly returned  
3. Validate that the "region" field exists in the response  
4. Validate that the "population" field exists in the response  

**Notes**

Tests implemented in Postman using JavaScript.

---

### Endpoint: GET /v3.1/region/europe

**Scenarios**

1. Validate that API returns status 200 for a valid region  
2. Validate that Portugal is present in the response  
3. Validate that Portugal's name in Japanese is correct  

**Notes**

Validation performed by iterating through the list of countries and locating a specific item (Portugal).