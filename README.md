# AWS - Criando Stacks no CloudFormation

---

<p align="justify">
📚 **Conteúdo Programático**
</p>

<p align="justify">
➡️ Dentro do módulo de Gerenciamento e Governança na AWS, estudamos:
</p>

<p align="justify">
CloudWatch → monitoramento e métricas.  
CloudTrail → auditoria e logs de ações.  
CloudFormation → automação de criação de recursos.  
IAM (Identity and Access Management) → gerenciamento de identidades.  
Policies e Roles → controle de permissões.  
Well-Architected Framework → boas práticas de arquitetura.  
CAF (Cloud Adoption Framework) → estratégia de adoção da nuvem.
</p>

---

<p align="justify">
⚡ **O que é o AWS CloudFormation**
</p>

<p align="justify">
É um processo que auxilia na automação de criação de recursos na AWS por meio de templates JSON ou YAML, permitindo versionamento desses templates.  
Com ele, podemos criar desde um recurso simples como um EC2 até arquiteturas robustas com vários recursos.
</p>

---

<p align="justify">
⚡ **Simplificar o gerenciamento de infraestrutura**
</p>

<p align="justify">
Para uma aplicação Web escalável que inclui um banco de dados de backend, é possível usar um grupo do Auto Scaling, um balanceador de carga do Elastic Load Balancing e uma instância de banco de dados do Amazon RDS.  
Ao usar cada serviço individualmente, você precisaria configurar tudo manualmente, aumentando a complexidade e o tempo.  
Com o CloudFormation, é possível criar ou modificar um template que descreve todos os recursos e suas propriedades, e a pilha cuidará de provisionar e configurar tudo automaticamente.  
Além disso, você pode excluir a pilha facilmente, removendo todos os recursos relacionados.
</p>

---

<p align="justify">
⚡ **Replicar sua infraestrutura com rapidez**
</p>

<p align="justify">
Se o seu aplicativo requer alta disponibilidade, é possível replicá-lo em várias regiões.  
O desafio da replicação é que todos os recursos precisam ser replicados, provisionados e configurados em cada região. O CloudFormation facilita esse processo.
</p>

---

<p align="justify">
⚡ **Controlar e rastrear alterações em sua infraestrutura**
</p>

<p align="justify">
É possível atualizar recursos de forma incremental, por exemplo, mudando o tipo de instância em um grupo de Auto Scaling.  
Se houver problemas, você pode reverter facilmente para a configuração original, sem precisar lembrar manualmente todas as alterações.
</p>

---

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

