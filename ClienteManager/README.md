# Aula de Recuperação de Java
## Desenvolvimento Desktop com Java Swing, NetBeans e PostgreSQL

**Projeto prático: ClienteManager | Professor Éder Silva**

## 1. Apresentação

Nesta aula vamos desenvolver juntos um sistema de gerenciamento de clientes. Vamos revisar a criação do banco de dados, interfaces gráficas, menus, eventos, JDBC, PreparedStatement, ResultSet, JTable, validação e CRUD. Vamos construir nosso sistema gradativamente, entendendo cada etapa.

## 2. Conhecendo nosso projeto

![Estrutura de navegação](imagens/navegacao.svg)

Teremos cinco campos de cadastro e um identificador automático.

| Campo | Tipo Java | Finalidade |
|---|---|---|
| ID | Integer | Identificador |
| Nome | String | Nome completo |
| CPF | String | Documento |
| Telefone | String | Contato |
| E-mail | String | Endereço eletrônico |
| Cidade | String | Cidade onde reside |

| CRUD | Operação | SQL |
|---|---|---|
| Create | Cadastrar | INSERT |
| Read | Consultar | SELECT |
| Update | Alterar | UPDATE |
| Delete | Excluir | DELETE |

# Parte 1. Banco de dados

## 3. Criando o banco no pgAdmin

1. Abra o pgAdmin 4 e expanda Servers e seu servidor PostgreSQL.
2. Informe a senha, caso solicitada.
3. Clique com o botão direito sobre Databases.
4. Selecione Create > Database.
5. Informe `bd_clientemanager` no campo Database.
6. Mantenha o proprietário `postgres`, se for seu usuário, e clique em Save.

## 4. Criando a tabela

Selecione o banco criado, clique com o botão direito e abra Query Tool. Digite o código e execute com F5.

```sql
CREATE TABLE cliente (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) NOT NULL UNIQUE,
    telefone VARCHAR(20),
    email VARCHAR(100),
    cidade VARCHAR(100)
);
```

`SERIAL` gera a numeração; `PRIMARY KEY` identifica o registro; `VARCHAR` armazena textos; `NOT NULL` exige um valor não nulo; `UNIQUE` impede a repetição do CPF no mesmo formato.

### 4.1. Inserindo registros fictícios para teste

```sql
INSERT INTO cliente (nome, cpf, telefone, email, cidade)
VALUES
('Maria Silva', '111.111.111-11', '51999990001', 'maria@example.com', 'Estância Velha'),
('João Santos', '222.222.222-22', '51999990002', 'joao@example.com', 'Novo Hamburgo'),
('Ana Oliveira', '333.333.333-33', '51999990003', 'ana@example.com', 'Portão');

SELECT * FROM cliente ORDER BY id;
```

![Resultado da consulta SQL](imagens/sql.svg)

# Parte 2. Criando o projeto Java

## 5. Criando o projeto no NetBeans

1. Abra File > New Project.
2. Selecione Java with Ant > Java Application.
3. Informe `ClienteManager` como nome do projeto.
4. Desmarque Create Main Class e clique em Finish.
5. Em Source Packages, clique com o botão direito e selecione New > Java Package. Informe `clientemanager`.

Vamos trabalhar sem DAO ou MVC para facilitar a revisão.

![Organização do projeto](imagens/projeto.svg)

## 6. Adicionando o driver PostgreSQL

Baixe uma versão compatível com seu Java em [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/download/).

Em Libraries, clique com o botão direito, selecione Add JAR/Folder, localize o arquivo JAR e confirme.

## 7. Criando a classe Conexao

Clique com o botão direito no pacote, selecione New > Java Class e informe `Conexao`.

```java
package clientemanager;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Conexao {
    private static final String URL =
        "jdbc:postgresql://localhost:5432/bd_clientemanager";
    private static final String USUARIO = "postgres";
    private static final String SENHA = "sua_senha";

    public static Connection conectar() throws SQLException {
        return DriverManager.getConnection(URL, USUARIO, SENHA);
    }
}
```

Substitua `sua_senha` pela senha local. `localhost` identifica o computador, `5432` é a porta padrão, `Connection` representa a conexão e `DriverManager` a abre. `SQLException` representa erros de banco. Não publique credenciais reais no GitHub.

# Parte 3. Tela principal

## 8. Construindo a interface

1. Clique com o botão direito no pacote e selecione New > JFrame Form.
2. Informe `FrmPrincipal` e clique em Finish.
3. Na aba Design, configure as propriedades do JFrame.

| Propriedade | Valor |
|---|---|
| title | ClienteManager |
| defaultCloseOperation | EXIT_ON_CLOSE |
| resizable | false |
| preferredSize | 800 x 500 |

Arraste Menu Bar da paleta. Adicione os menus e itens abaixo. Para alterar o nome da variável, clique com o botão direito e selecione Change Variable Name. Configure o texto na propriedade `text`.

| Componente | Texto | Variável |
|---|---|---|
| JMenu | Cadastro | mnuCadastro |
| JMenuItem | Cliente | mniCadastroCliente |
| JMenu | Consulta | mnuConsulta |
| JMenuItem | Cliente | mniConsultaCliente |
| JMenu | Sobre | mnuSobre |
| JMenuItem | Sobre o sistema | mniSobre |
| JMenu | Finalizar | mnuFinalizar |
| JMenuItem | Sair | mniSair |

Adicione dois JLabel centrais com os textos ClienteManager e Sistema de Gerenciamento de Clientes. Utilize fonte maior e negrito no título.

![Tela principal](imagens/principal.svg)

### 8.1. Centralizando a janela

Na aba Source, configure o construtor. Não altere manualmente o método `initComponents()` gerado pelo NetBeans.

```java
public FrmPrincipal() {
    initComponents();
    setLocationRelativeTo(null);
}
```

Crie mais dois JFrame Form no pacote: `FrmCadastroCliente` e `FrmConsultaCliente`.

### 8.2. Programando os menus

Na aba Design da tela principal, dê dois cliques em cada JMenuItem e insira o código correspondente dentro do evento gerado.

**Cadastro > Cliente**

```java
FrmCadastroCliente tela = new FrmCadastroCliente();
tela.setVisible(true);
```

**Consulta > Cliente**

```java
FrmConsultaCliente tela = new FrmConsultaCliente();
tela.setVisible(true);
```

Adicione a importação após a declaração do pacote:

```java
import javax.swing.JOptionPane;
```

**Sobre > Sobre o sistema**

```java
JOptionPane.showMessageDialog(this,
    "ClienteManager\nSistema de Gerenciamento de Clientes\n"
    + "Versão 1.0\nDesenvolvido em Java e PostgreSQL",
    "Sobre o Sistema", JOptionPane.INFORMATION_MESSAGE);
```

**Finalizar > Sair**

```java
int resposta = JOptionPane.showConfirmDialog(this,
    "Deseja realmente finalizar o sistema?", "Confirmação",
    JOptionPane.YES_NO_OPTION);
if (resposta == JOptionPane.YES_OPTION) {
    System.exit(0);
}
```

Execute FrmPrincipal com Shift + F6. Para executar o projeto com F6, configure a classe principal `clientemanager.FrmPrincipal` em Properties > Run. Teste todos os menus.

# Parte 4. Tela de cadastro

## 9. Construindo o formulário

Abra FrmCadastroCliente na aba Design.

| Propriedade | Valor |
|---|---|
| title | Cadastro de Clientes |
| defaultCloseOperation | DISPOSE_ON_CLOSE |
| resizable | false |

`DISPOSE_ON_CLOSE` fecha apenas a janela atual.

| Componente | Texto | Variável |
|---|---|---|
| JLabel | Cadastro de Clientes | lblTitulo |
| JLabel | Nome | lblNome |
| JTextField | Vazio | txtNome |
| JLabel | CPF | lblCpf |
| JFormattedTextField | Vazio | txtCpf |
| JLabel | Telefone | lblTelefone |
| JTextField | Vazio | txtTelefone |
| JLabel | E-mail | lblEmail |
| JTextField | Vazio | txtEmail |
| JLabel | Cidade | lblCidade |
| JTextField | Vazio | txtCidade |
| JButton | Cadastrar | btnCadastrar |
| JButton | Limpar | btnLimpar |
| JButton | Sair | btnSair |

![Tela de cadastro](imagens/cadastro.svg)

Selecione txtCpf, abra a propriedade formatterFactory, clique nos três pontos, escolha Mask e informe `###.###.###-##`. A máscara não valida os dígitos verificadores do CPF.

Configure background verde para Cadastrar, azul para Limpar e vermelho para Sair; foreground branco. A aparência pode variar conforme o Look and Feel.

Na aba Source, adicione após o pacote:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import javax.swing.JOptionPane;
```

```java
public FrmCadastroCliente() {
    initComponents();
    setLocationRelativeTo(null);
}
```

## 10. Programando o cadastro

Dentro da classe, fora do construtor e dos eventos, crie:

```java
private void cadastrarCliente() {
    String nome = txtNome.getText().trim();
    String cpf = txtCpf.getText().trim();
    String telefone = txtTelefone.getText().trim();
    String email = txtEmail.getText().trim();
    String cidade = txtCidade.getText().trim();

    if (nome.isEmpty() || !cpf.matches("\\d{3}\\.\\d{3}\\.\\d{3}-\\d{2}")) {
        JOptionPane.showMessageDialog(this, "Preencha o nome e o CPF corretamente!");
        return;
    }

    String sql = "INSERT INTO cliente "
        + "(nome, cpf, telefone, email, cidade) VALUES (?, ?, ?, ?, ?)";

    try (Connection conexao = Conexao.conectar();
         PreparedStatement stmt = conexao.prepareStatement(sql)) {
        stmt.setString(1, nome);
        stmt.setString(2, cpf);
        stmt.setString(3, telefone);
        stmt.setString(4, email);
        stmt.setString(5, cidade);
        stmt.executeUpdate();
        JOptionPane.showMessageDialog(this, "Cliente cadastrado com sucesso!");
        limparCampos();
    } catch (SQLException e) {
        JOptionPane.showMessageDialog(this, "Erro ao cadastrar cliente: " + e.getMessage());
    }
}
```

`getText()` captura o texto; `trim()` remove espaços nas extremidades. Os cinco pontos de interrogação representam os valores enviados na ordem nome, CPF, telefone, email e cidade. `PreparedStatement` separa dados do SQL. `executeUpdate()` executa a inserção. O try com recursos fecha automaticamente a conexão e o comando.

## 11. Limpando os campos

```java
private void limparCampos() {
    txtNome.setText("");
    txtCpf.setValue(null);
    txtTelefone.setText("");
    txtEmail.setText("");
    txtCidade.setText("");
    txtNome.requestFocus();
}
```

`setText()` altera o conteúdo, `setValue(null)` limpa o campo formatado e `requestFocus()` posiciona o cursor.

## 12. Programando os botões

Dê dois cliques em cada botão na aba Design e insira a chamada correspondente dentro do evento.

| Botão | Código |
|---|---|
| Cadastrar | `cadastrarCliente();` |
| Limpar | `limparCampos();` |
| Sair | `dispose();` |

## 13. Testando o cadastro

Cadastre Carlos Ferreira, CPF fictício `444.444.444-44`, telefone `51999990004`, email `carlos@example.com`, cidade Canoas. Confira a mensagem de sucesso e execute no pgAdmin:

```sql
SELECT * FROM cliente ORDER BY id;
```

# Parte 5. Tela de consulta

## 14. Construindo a interface

Abra FrmConsultaCliente na aba Design. Configure title como Consulta de Clientes, defaultCloseOperation como DISPOSE_ON_CLOSE, preferredSize como 1000 x 650 e resizable como true.

| Componente | Texto | Variável |
|---|---|---|
| JLabel | Consulta de Clientes | lblTitulo |
| JLabel | Pesquisar por nome | lblPesquisar |
| JTextField | Vazio | txtPesquisar |
| JButton | Pesquisar | btnPesquisar |
| JButton | Listar Todos | btnListar |
| JTable | | tblClientes |
| JLabel | ID | lblId |
| JTextField | Vazio | txtId |
| JLabel | Nome | lblNome |
| JTextField | Vazio | txtNome |
| JLabel | CPF | lblCpf |
| JFormattedTextField | Vazio | txtCpf |
| JLabel | Telefone | lblTelefone |
| JTextField | Vazio | txtTelefone |
| JLabel | E-mail | lblEmail |
| JTextField | Vazio | txtEmail |
| JLabel | Cidade | lblCidade |
| JTextField | Vazio | txtCidade |
| JButton | Alterar | btnAlterar |
| JButton | Excluir | btnExcluir |
| JButton | Limpar | btnLimpar |
| JButton | Sair | btnSair |

Desmarque editable de txtId. Configure a mesma máscara de CPF usada no cadastro.

![Tela de consulta](imagens/consulta.svg)

### 14.1. Configurando a JTable

Selecione a tabela e abra a propriedade model. Clique nos três pontos, configure zero linhas e seis colunas, todas não editáveis, na ordem abaixo.

| Índice | Título |
|---|---|
| 0 | ID |
| 1 | Nome |
| 2 | CPF |
| 3 | Telefone |
| 4 | E-mail |
| 5 | Cidade |

## 15. Programando a consulta

Adicione as importações após o pacote:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import javax.swing.JOptionPane;
import javax.swing.table.DefaultTableModel;
```

Crie o método dentro da classe, fora dos eventos:

```java
private void listarClientes() {
    DefaultTableModel modelo = (DefaultTableModel) tblClientes.getModel();
    modelo.setRowCount(0);
    String pesquisa = txtPesquisar.getText().trim();
    String sql = "SELECT * FROM cliente WHERE nome ILIKE ? ORDER BY nome";

    try (Connection conexao = Conexao.conectar();
         PreparedStatement stmt = conexao.prepareStatement(sql)) {
        stmt.setString(1, "%" + pesquisa + "%");
        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                modelo.addRow(new Object[] {
                    rs.getInt("id"), rs.getString("nome"),
                    rs.getString("cpf"), rs.getString("telefone"),
                    rs.getString("email"), rs.getString("cidade")
                });
            }
        }
    } catch (SQLException e) {
        JOptionPane.showMessageDialog(this, "Erro ao consultar clientes: " + e.getMessage());
    }
}
```

`DefaultTableModel` manipula os dados da JTable. `setRowCount(0)` limpa as linhas. `ILIKE` pesquisa sem diferenciar maiúsculas e minúsculas. Os símbolos `%` permitem localizar parte do nome; campo vazio retorna todos os clientes. `ResultSet` contém os registros e `rs.next()` avança para o próximo.

## 16. Carregando os clientes automaticamente

```java
public FrmConsultaCliente() {
    initComponents();
    setLocationRelativeTo(null);
    tblClientes.getTableHeader().setReorderingAllowed(false);
    tblClientes.setSelectionMode(javax.swing.ListSelectionModel.SINGLE_SELECTION);
    listarClientes();
}
```

Impedimos a troca de posição das colunas para preservar os índices e permitimos a seleção de uma linha por vez.

**Botão Pesquisar**

```java
limparCampos();
listarClientes();
```

**Botão Listar Todos**

```java
txtPesquisar.setText("");
limparCampos();
listarClientes();
```

O método limparCampos será criado na seção 20.

# Parte 6. Selecionando dados da JTable

## 17. Recuperando o cliente selecionado

Na aba Design, clique com o botão direito na tabela, selecione Events > Mouse > mouseClicked. Insira dentro do evento:

```java
int linha = tblClientes.getSelectedRow();
if (linha != -1) {
    txtId.setText(String.valueOf(tblClientes.getValueAt(linha, 0)));
    txtNome.setText(java.util.Objects.toString(tblClientes.getValueAt(linha, 1), ""));
    txtCpf.setText(java.util.Objects.toString(tblClientes.getValueAt(linha, 2), ""));
    txtTelefone.setText(java.util.Objects.toString(tblClientes.getValueAt(linha, 3), ""));
    txtEmail.setText(java.util.Objects.toString(tblClientes.getValueAt(linha, 4), ""));
    txtCidade.setText(java.util.Objects.toString(tblClientes.getValueAt(linha, 5), ""));
}
```

![Índices da JTable](imagens/indices.svg)

Os índices começam em zero. `getSelectedRow()` retorna -1 quando nenhuma linha está selecionada. `getValueAt(linha, 1)` recupera o nome. `Objects.toString()` transforma valores nulos em texto vazio. Nesta atividade a seleção dos dados é feita com o mouse.

# Parte 7. Alterando clientes

## 18. Criando o método alterarCliente

```java
private void alterarCliente() {
    if (txtId.getText().isEmpty()) {
        JOptionPane.showMessageDialog(this, "Selecione um cliente para alterar!");
        return;
    }
    String nome = txtNome.getText().trim();
    String cpf = txtCpf.getText().trim();
    if (nome.isEmpty() || !cpf.matches("\\d{3}\\.\\d{3}\\.\\d{3}-\\d{2}")) {
        JOptionPane.showMessageDialog(this, "Preencha o nome e o CPF corretamente!");
        return;
    }
    int id = Integer.parseInt(txtId.getText());
    String sql = "UPDATE cliente SET nome = ?, cpf = ?, telefone = ?, "
        + "email = ?, cidade = ? WHERE id = ?";
    try (Connection conexao = Conexao.conectar();
         PreparedStatement stmt = conexao.prepareStatement(sql)) {
        stmt.setString(1, nome);
        stmt.setString(2, cpf);
        stmt.setString(3, txtTelefone.getText().trim());
        stmt.setString(4, txtEmail.getText().trim());
        stmt.setString(5, txtCidade.getText().trim());
        stmt.setInt(6, id);
        int registros = stmt.executeUpdate();
        if (registros > 0) {
            JOptionPane.showMessageDialog(this, "Cliente alterado com sucesso!");
        } else {
            JOptionPane.showMessageDialog(this, "Cliente não encontrado!");
        }
        limparCampos();
        listarClientes();
    } catch (SQLException e) {
        JOptionPane.showMessageDialog(this, "Erro ao alterar cliente: " + e.getMessage());
    }
}
```

A cláusula `WHERE id = ?` garante que apenas o registro identificado seja alterado. Sem WHERE, todos os registros poderiam ser atualizados.

No evento do botão Alterar:

```java
alterarCliente();
```

Teste selecionando um cliente, alterando a cidade ou telefone e conferindo a tabela e o resultado de `SELECT * FROM cliente ORDER BY id;` no pgAdmin.

# Parte 8. Excluindo clientes

## 19. Criando o método excluirCliente

```java
private void excluirCliente() {
    if (txtId.getText().isEmpty()) {
        JOptionPane.showMessageDialog(this, "Selecione um cliente para excluir!");
        return;
    }
    int resposta = JOptionPane.showConfirmDialog(this,
        "Deseja realmente excluir o cliente " + txtNome.getText() + "?",
        "Confirmar Exclusão", JOptionPane.YES_NO_OPTION, JOptionPane.WARNING_MESSAGE);
    if (resposta != JOptionPane.YES_OPTION) {
        return;
    }
    int id = Integer.parseInt(txtId.getText());
    String sql = "DELETE FROM cliente WHERE id = ?";
    try (Connection conexao = Conexao.conectar();
         PreparedStatement stmt = conexao.prepareStatement(sql)) {
        stmt.setInt(1, id);
        int registros = stmt.executeUpdate();
        if (registros > 0) {
            JOptionPane.showMessageDialog(this, "Cliente excluído com sucesso!");
        } else {
            JOptionPane.showMessageDialog(this, "Cliente não encontrado!");
        }
        limparCampos();
        listarClientes();
    } catch (SQLException e) {
        JOptionPane.showMessageDialog(this, "Erro ao excluir cliente: " + e.getMessage());
    }
}
```

![Confirmação de exclusão](imagens/confirmacao.svg)

Utilizamos o ID para excluir somente o registro selecionado. Nunca esqueça WHERE. Se o usuário escolher Não ou fechar a confirmação, a operação será cancelada.

No evento do botão Excluir:

```java
excluirCliente();
```

## 20. Limpando os campos da consulta

```java
private void limparCampos() {
    txtId.setText("");
    txtNome.setText("");
    txtCpf.setValue(null);
    txtTelefone.setText("");
    txtEmail.setText("");
    txtCidade.setText("");
    tblClientes.clearSelection();
}
```

Este método é independente daquele criado no cadastro.

| Botão | Código dentro do evento |
|---|---|
| Limpar | `limparCampos();` |
| Sair | `dispose();` |

# Parte 9. Revisão

## 21. Comunicação com o banco

![Fluxo de comunicação](imagens/fluxo.svg)

O usuário utiliza os componentes Swing. Os eventos executam métodos Java, que utilizam a classe Conexao e JDBC para enviar instruções SQL. O PostgreSQL processa as instruções e devolve os resultados.

## 22. Resumo dos métodos

| Classe | Método | Responsabilidade |
|---|---|---|
| Conexao | conectar() | Abrir conexão |
| FrmCadastroCliente | cadastrarCliente() | Inserir registros |
| FrmCadastroCliente | limparCampos() | Limpar formulário |
| FrmConsultaCliente | listarClientes() | Consultar registros |
| FrmConsultaCliente | alterarCliente() | Atualizar registros |
| FrmConsultaCliente | excluirCliente() | Excluir registros |
| FrmConsultaCliente | limparCampos() | Limpar formulário |

## 23. Principais comandos Java

| Comando | Finalidade |
|---|---|
| getText() | Capturar texto |
| setText() | Definir texto |
| setValue() | Definir valor formatado |
| requestFocus() | Posicionar cursor |
| setVisible(true) | Exibir janela |
| dispose() | Fechar janela |
| System.exit(0) | Encerrar aplicação |
| getSelectedRow() | Identificar linha selecionada |
| getValueAt() | Recuperar valor da tabela |
| addRow() | Adicionar linha |
| setRowCount(0) | Limpar tabela |
| executeQuery() | Executar consulta |
| executeUpdate() | Executar modificação SQL |
| rs.next() | Percorrer registros |
| Integer.parseInt() | Converter texto em inteiro |

# Parte 10. Testes e avaliação

## 24. Checklist

- [ ] Banco de dados criado corretamente
- [ ] Tabela cliente criada corretamente
- [ ] Driver JDBC adicionado
- [ ] Conexão funcionando
- [ ] Tela principal centralizada
- [ ] Menu Cadastro funcionando
- [ ] Menu Consulta funcionando
- [ ] Menu Sobre funcionando
- [ ] Menu Finalizar com confirmação
- [ ] Cadastro funcionando
- [ ] Validação dos campos obrigatórios
- [ ] Impedimento de CPF duplicado no mesmo formato
- [ ] Botão Limpar do cadastro funcionando
- [ ] JTable carregada automaticamente
- [ ] Pesquisa por nome funcionando
- [ ] Botão Listar Todos funcionando
- [ ] Seleção de cliente funcionando
- [ ] Alteração funcionando
- [ ] Exclusão com confirmação funcionando
- [ ] Botões Sair fechando somente a janela correspondente

## 25. Possíveis erros

| Erro | Causa | Solução |
|---|---|---|
| No suitable driver | Driver ausente | Adicionar JAR |
| Connection refused | Servidor desligado ou porta incorreta | Verificar servidor e porta |
| Password authentication failed | Credenciais incorretas | Revisar Conexao |
| Database does not exist | Banco incorreto | Conferir URL |
| Relation cliente does not exist | Tabela não encontrada | Conferir criação da tabela |
| Duplicate key value | CPF duplicado | Utilizar outro CPF |
| Cannot find symbol | Nome incorreto | Conferir componentes e métodos |
| NumberFormatException | ID inválido | Conferir seleção |

## 26. Desafios complementares

1. Pesquisa por CPF: adicione um JComboBox com Nome e CPF e implemente a escolha do campo pesquisado.
2. Total de clientes: adicione um JLabel que apresente `tblClientes.getRowCount()`.
3. Validação de endereço eletrônico: valide o formato quando preenchido.
4. Identidade visual: personalize as três telas com cores, fontes e logotipo.
5. Persistência: cadastre um cliente, feche o sistema e confirme que ele continua disponível ao reabrir.

## 27. Sugestão de avaliação

| Critério | Pontuação |
|---|---:|
| Banco e tabela | 1,0 |
| Conexão | 1,0 |
| Tela principal e menus | 1,0 |
| Cadastro | 2,0 |
| Consulta e pesquisa | 2,0 |
| Alteração | 1,0 |
| Exclusão com confirmação | 1,0 |
| Organização e apresentação | 1,0 |
| **Total** | **10,0** |

## 28. Entrega

Apresente o sistema funcionando e entregue o projeto completo NetBeans, SQL de criação da tabela, driver JDBC (ou instruções para obtê-lo), README.md e todas as funcionalidades obrigatórias. Não publique senhas reais ou dados pessoais.

## 29. Considerações finais

Uma aula de recuperação não significa simplesmente refazer uma atividade. É uma oportunidade de compreender aquilo que ainda não ficou suficientemente consolidado.

Neste exercício, construímos uma aplicação desktop com interface gráfica, armazenamento permanente, navegação por menus, validação de dados e todas as operações fundamentais de um CRUD. Embora seja um sistema pequeno, os conceitos utilizados são os mesmos que encontraremos em sistemas comerciais de diferentes segmentos.

Mais importante do que copiar os códigos é compreender por que cada instrução existe, qual problema ela resolve e como podemos reutilizar esse conhecimento em nossos próximos projetos.

**Tenham calma, leiam cada instrução atentamente, testem cada etapa e não avancem enquanto não compreenderem o que acabaram de desenvolver.**

**Programar é compreender problemas e construir soluções.**

*Prof. Éder Silva*

> Nota técnica: os exemplos são didáticos, a validação de CPF verifica apenas o formato e os códigos não foram executados em uma instalação real do NetBeans com PostgreSQL. As imagens são representações das interfaces propostas.
