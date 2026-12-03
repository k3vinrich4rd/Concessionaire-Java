# Concessionária (Java)
> 📘 Repositório de estudo · curso Alura: Java Collections (listas, sets e mapas) · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Projeto criado, para praticar os conhecimentos aprendidos através do curso da empresa Alura
                
    
    Curso citado:
        * Java Collections: Dominando Listas, Sets e Mapas

## O que pratiquei aqui
- Domínio: `Car`, `Suv`, `Client`, `People`, `Address` e a classe `Concessionaire` com coleções
- Herança entre endereços (`AddressCommercial`, `AddressHome`)
- Exemplos executáveis em `test/`

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/test/TestInstanceConcessionaireCars.java`.

## Por onde começar a ler
- [`src/br/com/estudos/listas/poo/concessionaire/template/Concessionaire.java`](src/br/com/estudos/listas/poo/concessionaire/template/Concessionaire.java) — classe principal
- [`src/br/com/estudos/listas/poo/concessionaire/test/TestInstanceConcessionaireCars.java`](src/br/com/estudos/listas/poo/concessionaire/test/TestInstanceConcessionaireCars.java) — exemplo executável
- [`src/br/com/estudos/listas/poo/concessionaire/template/Suv.java`](src/br/com/estudos/listas/poo/concessionaire/template/Suv.java) — subclasse de `Car`

## O que eu faria diferente hoje
- Usar streams e `Optional` nas buscas e testar com JUnit 5.
- Mover para Maven.
