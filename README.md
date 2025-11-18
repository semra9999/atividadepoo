# Relatorio sobre Programacao Orientada a Objetos (POO)

A POO e basicamente um jeito de organizar o codigo pensando em **objetos**, como se cada parte do programa fosse um item do mundo real com suas proprias infos e comportamentos.

Ela surgiu porque os codigos antigos ficavam enormes e desorganizados, tudo misturado, cheio de funcoes soltas e dificil de dar manutencao.

A POO resolve isso deixando o codigo mais organizado, reutilizavel e facil de entender.

---

## Abstracao

Abstracao e pegar algo complexo do mundo real e representar no codigo apenas o que importa.  
Nao precisa colocar tudo, so o essencial.

### Exemplo:

```csharp
class Carro {
    public string modelo;
    public int velocidade;

    public void Acelerar() {
        velocidade += 10;
    }
}
```

---

## Encapsulamento

Encapsulamento e esconder partes internas de um objeto pra evitar bagunca.  
Voce controla o acesso usando `private`, `public`, etc.

### Exemplo:

```csharp
class Conta {
    private float saldo;

    public void Depositar(float valor) {
        if (valor > 0) {
            saldo += valor;
        }
    }

    public float VerSaldo() {
        return saldo;
    }
}
```

---

## Heranca

Heranca serve pra uma classe pegar caracteristicas de outra.  
Isso economiza codigo e deixa tudo mais organizado.

### Exemplo:

```csharp
class Animal {
    public void Respirar() {
        Console.WriteLine("respirando...");
    }
}

class Cachorro : Animal {
    public void Latir() {
        Console.WriteLine("au au");
    }
}
```

---

## Polimorfismo

Polimorfismo e quando metodos com o mesmo nome se comportam de jeitos diferentes dependendo do tipo do objeto.

### Exemplo:

```csharp
class Animal {
    public virtual void Falar() {
        Console.WriteLine("som generico");
    }
}

class Gato : Animal {
    public override void Falar() {
        Console.WriteLine("miau");
    }
}

class Cachorro : Animal {
    public override void Falar() {
        Console.WriteLine("au au");
    }
}
```

---

## Conclusao

Fazer esse relatorio ajudou a entender que POO deixa o codigo muito mais organizado e facil de manter.

Os pilares fazem total sentido quando a gente comeca a aplicar na pratica: fica mais simples criar sistemas grandes sem virar bagunca.

Aprendi que pensar em objetos deixa o desenvolvimento mais natural e mais proximo da vida real.
