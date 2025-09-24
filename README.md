AWS-criando-stacks-no-cloudFormation

📚 Conteúdo Programático

➡️ Dentro do módulo de Gerenciamento e Governança na AWS, estudamos:

CloudWatch → monitoramento e métricas.
CloudTrail → auditoria e logs de ações.
CloudFormation → automação de criação de recursos.
IAM (Identity and Access Management) → gerenciamento de identidades.
Policies e Roles → controle de permissões.
Well-Architected Framework → boas práticas de arquitetura.
CAF (Cloud Adoption Framework) → estratégia de adoção da nuvem.

⚡ O que é o AWS CloudFormation

É um processo que auxilia na automação de criação de recurso na AWS por meio de templates json ou yaml
conseguimos versionar estes templates. Com ele podemos criar deste um recurso simples como um EC2 até uma arquitetura robusta com vários recursos.

⚡Simplificar o gerenciamento de infraestrutura

Para uma aplicação Web escalável que também inclui um banco de dados de backend, é possível
usar um grupo do Auto Scaling, um balanceador de carga do Elastic Load Balancing e uma instância
de banco de dados do Amazon Relational Database Service. É possível utilizar cada serviço
individual para provisionar esses recursos e, depois de criar os recursos, você precisa configurá-los
para trabalharem em conjunto. Todas essas tarefas podem adicionar complexidade e tempo antes
que você consiga configurar e executar seu aplicativo.

Em vez disso, é possível criar ou modificar um modelo de CloudFormation existente. Um modelo
descreve todos os seus recursos e suas propriedades. Ao usar esse modelo para criar uma pilha do
CloudFormation, o CloudFormation provisionará o grupo do Auto Scaling, o balanceador de carga e
o banco de dados para você. Depois que a pilha tiver sido criada com êxito, seus recursos da AWS
estão em funcionamento. É possível excluir a pilha com facilidade, o que exclui todos os recursos
na pilha. Ao usar o CloudFormation, você gerencia facilmente um conjunto de recursos como uma
unidade.

⚡Replicar sua infraestrutura com rapidez

Se o seu aplicativo requer mais disponibilidade, é possível replicá-lo em várias regiões, de forma que
se uma região se tornar indisponível, os usuários ainda podem usar o aplicativo em outras regiões.
O desafio da replicação de seu aplicativo é que ele também exige que você replique seus recursos.
Além da necessidade de registrar todos os recursos que o seu aplicativo exige, também é necessário
provisionar e configurar esses recursos em cada região.

⚡Controlar e rastrear alterações em sua infraestrutura com facilidade

Em alguns casos, você pode ter recursos subjacentes que deseja atualizar de forma incremental. Por
exemplo, é possível mudar para um tipo de instância com maior desempenho em sua configuração
de execução do Auto Scaling, de modo que seja possível reduzir o número máximo de instâncias
no seu grupo do Auto Scaling. Se ocorrerem problemas após a conclusão da atualização, pode ser
necessário reverter sua infraestrutura para as configurações originais. Para fazer isso manualmente,
além da necessidade de lembrar quais recursos foram alterados, também é necessário saber quais
eram as configurações originais.

 ⚡Criando uma Stack pela AWS CLI

 aws cloudformation create-stack \
  --stack-name MinhaPrimeiraStack \
  --template-body file://template.json

➡️ Exemplo de arquivo **JSON** para criar buckets no **S3**:  

```json
"S3BackupBucket": {
  "Type": "AWS::S3::Bucket",
  "DeletionPolicy": "Retain",
  "Properties": {
    "AccessControl": "Private",
    "BucketName": "opentodo-backups",
    "LifecycleConfiguration": {
      "Rules": [
        {
          "ExpirationInDays": 15,
          "Status": "Enabled"
        }
      ]
    }
  }
}
