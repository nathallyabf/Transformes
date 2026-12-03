# A Base dos Autobots — Os 7 erros

## Erro 1: Loop com limite errado (`<=` em vez de `<`)
**Onde:** `GerenciadorAutobots.calcularEnergonTotal()`
**Boa prática violada:** Código correto / evitar índices manuais (off-by-one)
**Correção:** O `for (int i = 0; i <= lista.size(); i++)` tentava acessar o índice 3 numa lista de 3 elementos (último índice válido = 2), causando `IndexOutOfBoundsException`. Troquei por `for-each`, que elimina o índice e, com ele, a possibilidade desse erro.

## Erro 2: Comparação de String com `==`
**Onde:** `GerenciadorAutobots.buscar()`
**Boa prática violada:** String sempre com `.equals()`
**Correção:** `==` compara a referência do objeto, não o texto. `buscar(new String("Bumblebee"))` retornaria `null`. Passei a usar `autobot.getNome().equals(nome)`.

## Erro 3: `catch` vazio (exceção engolida)
**Onde:** `GerenciadorAutobots.reparar()`
**Boa prática violada:** Tratamento de exceções (catch nunca vazio) / não usar `Exception` genérica
**Correção:** O erro "Energon negativo" acontecia e desaparecia sem aviso. Removi o `try/catch`, criei a `ReparoException`, registro o problema no log (`Logger`, nível SEVERE) e lanço a exceção para quem chamou saber que o reparo falhou.

## Erro 4: Campos públicos (falta de encapsulamento)
**Onde:** `Autobot.java` (campos `n`, `e`, `nivel`)
**Boa prática violada:** Encapsulamento (campos sempre `private`)
**Correção:** Campos agora são `private` (`nome` e `nivel` também `final`). Acesso por `getNome()`, `getEnergon()`, `getNivel()`. O aumento de Energon passa por `adicionarEnergon()`, único ponto de alteração.

## Erro 5: Números mágicos
**Onde:** `GerenciadorAutobots.classificar()` (500 e 200) e `reparar()` (100)
**Boa prática violada:** Constantes em vez de números mágicos
**Correção:** Criei `LIMITE_ENERGON_ELITE = 500.0`, `LIMITE_ENERGON_PADRAO = 200.0` e `ENERGON_RECUPERADO_NO_REPARO = 100.0`.

## Erro 6: Nomes que não dizem nada
**Onde:** `Autobot` (`n`, `e`), `GerenciadorAutobots` (`lista`, `a`, `ex`) e parâmetros dos métodos
**Boa prática violada:** Nomenclatura clara
**Correção:** `n` → `nome`, `e` → `energon`, `a` → `autobot`, `lista` → `autobots`. O `ex` desapareceu junto com o catch vazio.

## Erro 7: Documentação que não explica o porquê
**Onde:** Javadocs de `Autobot` e `GerenciadorAutobots` ("Gerencia os Autobots da base.") e métodos sem Javadoc
**Boa prática violada:** Documentação (Javadoc) que explica a intenção, não o óbvio
**Correção:** Javadoc reescrito com a razão de cada decisão: por que `equals`, por que o reparo falha com Energon negativo, para que servem as faixas de classificação, por que os campos são privados, com `@param`, `@return` e `@throws`.

---

## Saída esperada (conferida)
```
Energon total: 1350.0
Encontrado: Bumblebee
Energon do Ratchet: 280.0
Classificacao: PADRAO
```

## Como rodar
```
mvn compile
mvn exec:java -Dexec.mainClass="com.cybertron.autobot.Main"
```
