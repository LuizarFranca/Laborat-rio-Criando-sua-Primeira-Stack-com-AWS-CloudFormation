# Laborat-rio-Criando-sua-Primeira-Stack-com-AWS-CloudFormation
Laboratório prático para Stack com AWS CloudFormation
Objetivo:
Implementar sua primeira Stack CloudFormation para automatizar a criação de recursos AWS.
O laboratório servirá como material de apoio para estudos e futuras implementações.

 - Pré-requisitos

1.Conta AWS ativa (Free Tier é suficiente).
2.Permissões de acesso ao CloudFormation, EC2, S3 e IAM.
3.AWS CLI configurado (opcional, mas recomendado).
4.Editor de texto (VS Code, por exemplo).


Etapas do Laboratório
1. Criar um bucket S3

Esse bucket será usado para armazenar os arquivos do CloudFormation, logs e templates futuros.

1.Vá até o console AWS → S3 → Create bucket
 -Nome: lab-cloudformation-luiza
 -Região: us-east-1 (ou outra de sua preferência)
 -Mantenha as opções padrão


2. Criar o Template CloudFormation

Crie um arquivo chamado primeira-stack.yml com o seguinte conteúdo básico:
tipo da linguagem:yaml

AWSTemplateFormatVersion: '2010-09-09'
Description: "Primeira Stack - EC2 + Security Group"

Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Permitir SSH e HTTP"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0c55b159cbfafe1f0  # Amazon Linux 2 (exemplo)
      SecurityGroupIds:
        - !Ref MySecurityGroup
      Tags:
        - Key: Name
          Value: "PrimeiraInstanciaCFN"


3. Fazer o upload do template
-Acesse AWS CloudFormation → Create Stack → With new resources (standard)
-Escolha Upload a template file e envie o primeira-stack.yml
-Clique em Next → Dê um nome à stack, como PrimeiraStackLuiza
-Continue com Next até Create stack


4. Validar a criação
Aguarde até o status mudar para CREATE_COMPLETE.
Verifique:
 -No EC2, há uma instância em execução.
 -No Security Groups, há um grupo com as portas 22 e 80 abertas.

5. Deletar e recriar (para fixar o conceito de IaC)
No CloudFormation, selecione a stack → Delete
-Recrie a stack modificando, por exemplo, o nome da instância.
-Isso reforça o conceito de infraestrutura declarativa e reprodutível.


#Extensões do Laboratório
Depois de dominar o básico, você pode:
-Criar outputs (para exibir o IP público da instância).
-Adicionar parâmetros (por exemplo, tipo de instância).
-Integrar com AWS Step Functions, Lambda, ou CodePipeline.
Versionar seus templates no GitHub.

#Resultado Esperado
-Entender o ciclo completo de criação, atualização e exclusão de stacks.
-Ter um modelo reutilizável para projetos futuros.
-Consolidar o uso prático do CloudFormation.
