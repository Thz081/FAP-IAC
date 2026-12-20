# FAP-IAC

Entrega original do laboratório de Terraform e Docker. O exercício cria um container Ubuntu 22.04 com o provider Docker.

## Onde continuar

As correções, os testes e os exemplos de execução ficam no [ALPHATECH-IAC](https://github.com/Thz081/ALPHATECH-IAC). Abra as próximas tarefas nas [issues do laboratório](https://github.com/Thz081/ALPHATECH-IAC/issues).

O código em [terraform](terraform/) preserva a entrega do curso. As duas cópias compartilhavam o mesmo diretório no commit `c363b91`. Para comparar a entrega com a versão atual, execute na pasta que contém os dois clones:

```bash
diff -ru --exclude=.terraform FAP-IAC/terraform ALPHATECH-IAC/terraform
```

O comando mostra as diferenças sem alterar os arquivos. O lockfile da versão mantida pode incluir verificações para outras plataformas.
