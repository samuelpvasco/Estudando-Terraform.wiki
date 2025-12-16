# Descomplicando Terraform 1 - Linux Tips

Anotações dos conceitos do curso de terraform.

## Entendendo o Terraform
  O terraform utiliza um tipo de formatação HCL que contém as descrições de como a máquina deve ser criada.

  Ele se conecta na Cloud por meio de uma API, gerando comandos de acordo com a descrição das configurações da infra que deve ser criada.

  Ele possui um state file, que é um arquivo gerado pelo terraform quando um arquivo de configuração é executado, armazenando os um tipo de estado (Armazena as configurações anteriores da infraestrutura da Cloud) e existem algumas coisas que podem ser feitas por meio desse arquivo:
  O state file  profissionalmente é alocado no S3, para que os outros desenvolvedores possam utilizar o state file atualizado em suas tarefas.

  - **Existe no arquivo de definição, mas não no state file:** O terraform adiciona o que foi gerado pelo arquivo de definição no state file.

  - **Existe no state file, mas não no state file:** O terraform apaga o "registro" desse item do state file caso esse item não se encontre mais no arquivo de definição.

  - **Mudança de parâmetros:** O terraform atualiza o registro dessa infraestrutura Cloud, corrigindo para os parâmetros do arquivo de definição, apenas modificando o item.

  - **Existe no state file, mas não na cloud:** Dependendo da situação o terraform cria o registro do state file na cloud.

  ## Principais casos de uso do Terraform

- **Multi-Cloud Deployment:** É possível utilizar terraform para gerar recursos em diversas clouds diferentes como a Google Cloud Plataform, Azure, AWS e entre outras clouds.

- Ferramentas de monitoramento e deployment de aplicações: O terraform pode ser usado para gerenciar ferramentas de monitoramento e para gerenciar o deploy de aplicações dentro das clouds.

## Infraestrutura Mutável vs Imutável

- **Mutável:** Uma infraestrutura mutável é uma infraestrutura que permite alteração (Por exemplo trocar o Apache2 e nginx), ou seja, um infraestrutura que permite modificação de forma geral.

    - Snow Flake (Floco de neve):* após diversas modificações, não se sabe exatamente como o servidor está, tornando a infraestrutura frágil. Não é posssível replicar uma infra snowflake em sua intégra, pois não se sabem todos os processos pelos quais essa infraestrutura passou.

- **Imutável**: Se há a necessidade de mudança, não se altera a infraestrutura inicial, mas que outra seja criada e configurada para funcionar corretamente, e então se tem uma nova máquina, que pode ser replicada de forma simples e rápida.

  - Não é possível que uma infra *Imutável* se torne snowflake, porque ela não se modifica e sim é recriada novamente, evitando a sobreposição de uma configuração.