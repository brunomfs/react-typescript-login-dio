# Tela de login com validação em React e TypeScript

Desafio do módulo React com TypeScript da Formação React Developer da DIO.

## Demonstração

![Tela de login com mensagens de validação e botão Entrar desabilitado](docs/login.png)

## O que foi implementado

O projeto-base usa React Hook Form e Yup para validar e-mail e senha. Ambos são obrigatórios, o e-mail precisa ter formato válido e a senha deve ter pelo menos seis caracteres.

O desafio conecta o estado `isValid` ao botão com `disabled={!isValid}`. Enquanto o formulário estiver inválido, o botão **Entrar** fica desabilitado e aparece com opacidade reduzida. Quando os campos passam na validação, o botão é habilitado.

## Como rodar

Na raiz do projeto, execute os comandos:

```powershell
npm ci
npm start
```

Abra a [tela de login](http://localhost:3000). Para conferir a validação, digite um e-mail inválido ou uma senha curta e saia do campo com **Tab**. Depois, preencha um e-mail válido e uma senha de pelo menos seis caracteres para habilitar o botão.

O exercício demonstra validação no formulário. Para a entrega, o comportamento esperado termina na habilitação do botão.

## Projeto-base

[Desafio 4 da Formação React Developer da DIO](https://github.com/digitalinnovationone/trilha-react-desafio-4)
