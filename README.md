# Active-Directory-LAB
Enterprise Active Directory infrastructure lab simulating a corporate environment, including Windows Server, AD DS, DNS, Organizational Units, Group Policies (GPO), identity management and domain-joined workstations using Hyper-V.

Aurora | Active Directory e Políticas de Grupo
Thiago Carvalho · Windows Server 2022 · AD DS · DNS · Hyper-V

Como restringir o acesso ao Painel de Controle para o RH e manter o acesso da TI na mesma estação?

Esse foi o primeiro cenário que implementei na Aurora, empresa fictícia que uso para estudar administração de ambientes Windows. Criei o domínio aurora.test, ingressei a estação PC01 e configurei uma política de usuário para o RH.

01 · Controle de acesso por departamento
Vinculei a política GPO-USR-RH-Bloquear-Painel-Controle à unidade organizacional (OU) do RH. Como a restrição precisa acompanhar a pessoa que inicia a sessão, configurei a GPO na seção Configuração do Usuário.

Para conferir o alcance da política, mantive a estação e troquei apenas a conta. Estes são os resultados esperados em cada sessão.
Conta na PC01	GPO do RH em gpresult /r /scope user	Painel de Controle e Configurações
Usuário da OU RH	Aparece entre as políticas aplicadas	Acesso bloqueado
Usuário da OU TI	Ausente das políticas aplicadas	Acesso permitido


Se a TI também encontrar o bloqueio, o primeiro passo é comparar as políticas aplicadas nas duas sessões. Se a GPO do RH aparecer em ambas, vale conferir a localização das contas e os vínculos da GPO.
[!NOTE]
A política restringe o acesso às interfaces do Windows. Outros meios de alterar configurações podem continuar disponíveis.

Ambiente do laboratório
Componente	Configuração	Função
DC01	Windows Server 2025 · 192.168.10.10/24	Controlador de domínio e servidor DNS
PC01	Windows 11 Pro · 192.168.10.20/24	Estação compartilhada para os testes
SW-LAB-AD	Switch privado do Hyper-V	Conexão entre as duas máquinas virtuais


A PC01 usa o DC01 como único servidor DNS para localizar os serviços do domínio. As duas VMs estão na mesma sub-rede isolada e se comunicam sem gateway.
02 · DHCP — planejado
A próxima etapa é substituir o IP fixo da PC01 por uma concessão DHCP. O DC01 manterá o endereço estático. Para validar a mudança, vou conferir se a estação recebe o DNS correto, localiza o domínio e mantém o comportamento esperado para RH e TI.
