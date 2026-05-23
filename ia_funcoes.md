Quais cuidados devo ter ao criar funções em dart?

Ao criar funções em Dart, alguns cuidados ajudam muito em legibilidade, manutenção, reutilização e performance do código. As principais boas práticas são:

1. Dê nomes claros e objetivos

O nome da função deve explicar exatamente o que ela faz.

✅ Bom:

calculateTotalPrice()
fetchUserData()
isValidEmail()

❌ Evite:

calc()
doStuff()
teste()
2. Faça a função ter apenas uma responsabilidade

Uma função deve resolver apenas um problema.

❌ Ruim:

void processOrder() {
  validateOrder();
  saveOrder();
  sendEmail();
  generateInvoice();
}

✅ Melhor:

bool validateOrder() {}

void saveOrder() {}

void sendConfirmationEmail() {}

void generateInvoice() {}

Isso facilita:

manutenção
testes
reutilização
depuração
3. Evite funções muito grandes

Se a função passou de muitas linhas, provavelmente ela pode ser dividida.

Sinais de alerta:

muitos if
muitos loops
comentários explicando blocos
muitas variáveis locais
4. Tipagem explícita melhora legibilidade

Evite usar dynamic sem necessidade.

✅ Melhor:

String getUserName() {
  return 'Gustavo';
}

❌ Evite:

dynamic getUserName() {
  return 'Gustavo';
}
5. Use tipos de retorno corretos

Nunca deixe uma função retornar algo “sem querer”.

✅:

int sum(int a, int b) {
  return a + b;
}

✅ Quando não retorna nada:

void printMessage() {
  print('Olá');
}
6. Prefira parâmetros nomeados quando houver muitos argumentos

Melhora MUITO a leitura.

❌:

createUser('Gustavo', 20, true, 'SC');

✅:

createUser(
  name: 'Gustavo',
  age: 20,
  isAdmin: true,
  state: 'SC',
);

Exemplo:

void createUser({
  required String name,
  required int age,
  bool isAdmin = false,
}) {
  print(name);
}
7. Use valores padrão com cuidado

Ajuda a evitar null e simplifica chamadas.

void showMessage([String message = 'Olá']) {
  print(message);
}
8. Evite efeitos colaterais desnecessários

Funções previsíveis são melhores.

❌:

int total = 0;

void add(int value) {
  total += value;
}

✅:

int add(int currentTotal, int value) {
  return currentTotal + value;
}

Funções puras são mais fáceis de testar.

9. Tome cuidado com null safety

Sempre considere valores nulos.

✅:

String getName(String? name) {
  return name ?? 'Desconhecido';
}

❌ Evite:

String getName(String? name) {
  return name!;
}

O ! pode causar exceção em runtime.

10. Use arrow functions em funções simples

Deixa o código mais limpo.

✅:

int square(int x) => x * x;

❌ Desnecessário:

int square(int x) {
  return x * x;
}
11. Evite duplicação

Se percebeu código repetido, transforme em função.

❌:

print('==========');
print(title);
print('==========');

✅:

void printHeader(String title) {
  print('==========');
  print(title);
  print('==========');
}
12. Use async/await corretamente

Evite misturar .then() com await.

✅:

Future<void> loadUser() async {
  final user = await fetchUser();
  print(user);
}

❌:

fetchUser().then((user) async {
  print(user);
});
13. Evite funções fazendo acesso direto a tudo

Evite acoplamento excessivo.

❌:

void save() {
  database.users.table.insert(...);
}

Melhor separar responsabilidades:

class UserRepository {
  void saveUser() {}
}
14. Documente funções importantes

Principalmente funções complexas.

/// Calcula desconto baseado na idade do cliente.
double calculateDiscount(int age) {
  return age > 60 ? 0.2 : 0;
}
15. Prefira retornar valores ao invés de imprimir

❌:

void sum(int a, int b) {
  print(a + b);
}

✅:

int sum(int a, int b) {
  return a + b;
}

Isso permite reutilização.

16. Evite muitos parâmetros

Se a função recebe muitos dados:

talvez precise de uma classe
talvez esteja fazendo coisas demais

❌:

createUser(String name, int age, String city, String state, String phone)

✅:

createUser(User user)
17. Pense na reutilização

Funções genéricas costumam durar mais.

❌:

calculateBlumenauTax()

✅:

calculateCityTax(String city)
18. Use funções pequenas para facilitar testes

Quanto menor e mais previsível:

mais fácil testar
menos bugs
manutenção mais simples
Métodos importantes relacionados a funções em Dart
Funções anônimas
final numbers = [1, 2, 3];

numbers.forEach((number) {
  print(number);
});
Higher-order functions

Funções que recebem funções.

void execute(Function action) {
  action();
}
Typedef

Útil para callbacks complexos.

typedef OnClick = void Function(String text);
O que geralmente NÃO é recomendado
usar dynamic sem necessidade
funções gigantes
muitos parâmetros
usar ! sem validar null
misturar responsabilidades
imprimir ao invés de retornar
lógica duplicada
funções dependentes de variáveis globais
funções com nomes genéricos
Documentação oficial do Dart sobre funções

Dart Functions Documentation

Posso chamar minha função dentro dela mesma?

Sim. Isso se chama recursão.

Uma função recursiva é uma função que chama ela mesma durante a execução.

Exemplo simples:

void countdown(int number) {
  if (number <= 0) {
    print('Fim!');
    return;
  }

  print(number);

  countdown(number - 1);
}

Uso:

countdown(5);

Saída:

5
4
3
2
1
Fim!
O cuidado MAIS importante: condição de parada

Toda recursão precisa de uma condição para parar.

Sem isso, a função entra em loop infinito e gera:

Stack Overflow
consumo excessivo de memória
travamento

❌ Exemplo errado:

void infinite() {
  infinite();
}

Isso nunca termina.

Exemplo clássico: fatorial
int factorial(int n) {
  if (n <= 1) {
    return 1;
  }

  return n * factorial(n - 1);
}

Uso:

print(factorial(5));

Resultado:

120
Como a recursão funciona

Para factorial(5):

5 * factorial(4)
5 * 4 * factorial(3)
5 * 4 * 3 * factorial(2)
5 * 4 * 3 * 2 * factorial(1)
5 * 4 * 3 * 2 * 1
Quando recursão é útil

Recursão costuma ser boa para:

árvores
menus aninhados
estruturas hierárquicas
algoritmos matemáticos
busca em grafos
navegação em pastas
Fibonacci
parsing
Exemplo com lista aninhada
void printItems(List items) {
  for (final item in items) {
    if (item is List) {
      printItems(item);
    } else {
      print(item);
    }
  }
}
Cuidados importantes em Dart
1. Evite recursões muito profundas

Dart NÃO otimiza bem chamadas recursivas profundas.

Isso pode causar:

Stack Overflow
2. Às vezes loop é melhor

❌ Recursão:

int sum(int n) {
  if (n == 0) return 0;

  return n + sum(n - 1);
}

✅ Iterativo:

int sum(int n) {
  int total = 0;

  for (int i = 1; i <= n; i++) {
    total += i;
  }

  return total;
}

Loops geralmente:

usam menos memória
são mais rápidos
evitam stack overflow
Diferença entre recursão direta e indireta
Direta

A função chama ela mesma:

void a() {
  a();
}
Indireta

Uma função chama outra que chama a primeira:

void a() {
  b();
}

void b() {
  a();
}
Boa prática

Antes de usar recursão, pergunte:

isso realmente fica mais simples?
há risco de profundidade enorme?
um loop resolveria melhor?

Recursão é poderosa, mas deve ser usada com cuidado.

Existe limite de parâmetros a serem recebidos em uma função?

Tecnicamente, no Dart existe um limite interno muito alto, mas na prática você não deve criar funções com muitos parâmetros.

Quando uma função recebe parâmetros demais, isso normalmente indica:

responsabilidade excessiva
baixa legibilidade
dificuldade de manutenção
maior chance de erro
dificuldade de testes
Exemplo ruim
void createUser(
  String name,
  int age,
  String city,
  String state,
  String phone,
  String email,
  bool isAdmin,
  bool isActive,
  DateTime createdAt,
) {
}

Problemas:

difícil lembrar ordem
fácil trocar valores
difícil ler
manutenção ruim
Melhor abordagem: parâmetros nomeados

✅ Muito mais legível:

void createUser({
  required String name,
  required int age,
  required String city,
  required String state,
  String? phone,
  String? email,
  bool isAdmin = false,
  bool isActive = true,
}) {
}

Uso:

createUser(
  name: 'Gustavo',
  age: 20,
  city: 'Blumenau',
  state: 'SC',
);
Melhor ainda: usar classes/objetos

Quando existem muitos dados relacionados, normalmente é melhor usar uma classe.

class User {
  final String name;
  final int age;
  final String city;

  User({
    required this.name,
    required this.age,
    required this.city,
  });
}

Função:

void createUser(User user) {
  print(user.name);
}
Quantidade ideal de parâmetros

Não existe regra fixa, mas geralmente:

Quantidade	Situação
1–3	Excelente
4–5	Aceitável
6+	Vale reconsiderar
10+	Forte sinal de problema
Tipos de parâmetros no Dart
1. Posicionais obrigatórios
void sum(int a, int b) {}
2. Posicionais opcionais

Usam []

void showMessage([String message = 'Olá']) {
  print(message);
}
3. Nomeados opcionais

Usam {}

void createUser({
  String? name,
  int? age,
}) {
}
4. Nomeados obrigatórios

Usam required

void createUser({
  required String name,
  required int age,
}) {
}
Cuidados importantes
1. Evite muitos bools

❌:

saveUser(true, false, true);

Ninguém entende isso rapidamente.

✅:

saveUser(
  isAdmin: true,
  sendEmail: false,
  isActive: true,
);
2. Cuidado com ordem de parâmetros

❌:

createUser('SC', 'Gustavo');

Era:

createUser(name, state)

Muito fácil errar.

3. Prefira imutabilidade

Use final nos parâmetros internos quando possível:

void process(final String text) {
  print(text);
}
Em Flutter isso é MUITO comum

Widgets frequentemente usam parâmetros nomeados:

Container(
  width: 100,
  height: 100,
  color: Colors.blue,
)

Isso melhora:

autocomplete
leitura
manutenção
Documentação oficial sobre parâmetros em Dart

Dart Function Parameters Documentation

É recomendado usar de dynamic nos parâmetros de uma função?

Na maioria dos casos, não é recomendado usar dynamic em parâmetros de funções.

O ideal em Dart é usar tipagem explícita para:

segurança
autocomplete
manutenção
legibilidade
evitar erros em runtime
Problema do dynamic

Quando usa dynamic, o Dart praticamente desativa a verificação de tipo naquele valor.

❌ Exemplo:

void printName(dynamic value) {
  print(value.toUpperCase());
}

Isso pode funcionar:

printName('Gustavo');

Mas isso quebra:

printName(10);

Erro:

NoSuchMethodError

Porque int não possui toUpperCase().

Melhor abordagem: tipagem explícita

✅:

void printName(String value) {
  print(value.toUpperCase());
}

Agora o erro aparece antes da execução.

Benefícios da tipagem forte
1. Segurança

O compilador ajuda você.

2. Melhor autocomplete

A IDE entende os métodos disponíveis.

3. Código mais legível
void calculatePrice(double value)

Você entende imediatamente o esperado.

4. Menos bugs

Grande parte dos erros aparece em compilação.

Quando dynamic pode fazer sentido

Existem situações específicas.

1. APIs muito flexíveis

Exemplo:

Map<String, dynamic> json

Muito comum com JSON.

2. Dados externos

Quando o tipo realmente é desconhecido.

dynamic response = api.get();
3. Interoperabilidade

Integrações:

JavaScript
plataformas nativas
bibliotecas antigas
Prefira Object ao invés de dynamic quando possível

Muita gente não conhece essa diferença.

dynamic

Desativa verificações.

Object

Ainda mantém segurança de tipo.

Exemplo

❌:

void process(dynamic value) {
  value.toUpperCase();
}

✅:

void process(Object value) {
  print(value);
}

Agora o Dart impede chamadas inválidas.

Melhor ainda: generics

Ao invés de dynamic, muitas vezes use generics.

❌:

dynamic firstItem(List items) {
  return items.first;
}

✅:

T firstItem<T>(List<T> items) {
  return items.first;
}

Mais seguro e reutilizável.

Sinais de uso ruim de dynamic
usar em tudo
evitar aprender tipos
resolver erro rápido
funções sem contrato claro
parâmetros “aceitam qualquer coisa”
Regra prática
Use:
String
int
double
bool
classes
generics
Object
Evite:
dynamic desnecessário
Exemplo de boa prática

✅:

double calculateDiscount(double price) {
  return price * 0.1;
}

❌:

dynamic calculateDiscount(dynamic price) {
  return price * 0.1;
}
Documentação oficial do Dart sobre dynamic

Dart Type System Documentation

Quando usar os operadores de valores opcionais e valores requeridos em uma função dart?

Em Dart, os operadores de valores opcionais e valores requeridos (required) são usados principalmente em parâmetros nomeados de funções e construtores.

Eles ajudam a criar APIs mais:

seguras
legíveis
previsíveis
fáceis de usar
1. Parâmetros opcionais

São usados quando o valor:

não é obrigatório
possui valor padrão
pode ou não ser informado
Exemplo
void showMessage({
  String message = 'Olá',
}) {
  print(message);
}

Uso:

showMessage();
showMessage(message: 'Bem-vindo');
Quando usar parâmetros opcionais

✅ Quando o dado:

possui valor padrão
é complementar
não é essencial
pode variar conforme contexto
Bons exemplos
void createButton({
  String text = 'Salvar',
  bool enabled = true,
})
void fetchUsers({
  int limit = 10,
  int page = 1,
})
2. Parâmetros requeridos (required)

Use quando a função NÃO consegue funcionar corretamente sem aquele valor.

Exemplo
void createUser({
  required String name,
  required int age,
}) {
  print(name);
}

Uso:

createUser(
  name: 'Gustavo',
  age: 20,
);
Se esquecer um required

O Dart mostra erro em compilação:

❌:

createUser(name: 'Gustavo');

Erro:

The parameter 'age' is required.
Quando usar required

✅ Quando:

o dado é essencial
sem ele a função perde sentido
não existe valor padrão válido
Exemplo prático
❌ Ruim
void sendEmail({
  String? to,
  String? subject,
}) {
  print(to!.toUpperCase());
}

Problema:

aceita null
usa !
pode quebrar
✅ Melhor
void sendEmail({
  required String to,
  required String subject,
}) {
  print(to.toUpperCase());
}

Muito mais seguro.

3. Valores opcionais nulos (?)

Use ? quando o valor pode realmente ser nulo.

Exemplo
void updateUser({
  String? phone,
}) {
  print(phone);
}

Aqui o telefone é opcional e pode ser:

informado
omitido
nulo
Diferença importante
Opcional com valor padrão
String message = 'Olá'

Nunca será nulo.

Opcional anulável
String? message

Pode ser nulo.

Qual devo preferir?

Na maioria dos casos:

✅ Prefira valor padrão:

bool enabled = true

Ao invés de:

bool? enabled

Porque evita verificações nulas desnecessárias.

Exemplo completo
void createAccount({
  required String name,
  required String email,
  String? phone,
  bool isAdmin = false,
}) {
  print(name);
}
Como decidir
Use required

Quando:

a função precisa obrigatoriamente do valor
Use opcional com valor padrão

Quando:

existe um padrão lógico
Use ?

Quando:

o valor pode realmente não existir
O que evitar
❌ Muitos parâmetros anuláveis
void createUser({
  String? name,
  int? age,
  String? city,
})

Isso costuma gerar:

vários if
vários !
mais bugs
Melhor abordagem
void createUser({
  required String name,
  required int age,
  String city = 'Não informado',
})
Boa prática muito importante

Evite isso:

required String? name

Isso significa:

obrigatório passar
mas pode passar null

Quase sempre é confuso.

Documentação oficial do Dart sobre parâmetros

Dart Function Parameters Documentation

O que são parâmetros nomeados em uma função? 

Parâmetros nomeados são parâmetros passados pelo nome ao chamar uma função, em vez da posição.

Eles usam {} na declaração da função.

Exemplo básico
void createUser({
  required String name,
  required int age,
}) {
  print('$name - $age');
}

Chamada:

createUser(
  name: 'Gustavo',
  age: 20,
);
Diferença para parâmetros posicionais
Posicionais

A ordem importa.

void createUser(String name, int age) {}

Uso:

createUser('Gustavo', 20);

Problema:

fácil trocar valores
leitura pior
Nomeados

A ordem não importa.

void createUser({
  required String name,
  required int age,
}) {}

Uso:

createUser(
  age: 20,
  name: 'Gustavo',
);
Vantagens dos parâmetros nomeados
1. Código mais legível

✅:

createUser(
  name: 'Gustavo',
  age: 20,
  isAdmin: true,
);

Você entende imediatamente cada valor.

2. Evita erros de ordem

❌ Posicional:

createUser('SC', 'Gustavo');

Era:

createUser(name, state)

Erro fácil de acontecer.

3. Melhor manutenção

Adicionar novos parâmetros fica mais simples.

4. Muito usado no Flutter

Exemplo clássico:

Container(
  width: 100,
  height: 100,
  color: Colors.blue,
)

Sem parâmetros nomeados isso seria confuso.

Sintaxe
Parâmetros nomeados opcionais
void showMessage({
  String message = 'Olá',
}) {
  print(message);
}
Parâmetros nomeados obrigatórios

Usam required.

void login({
  required String email,
  required String password,
}) {
}
Misturando posicionais e nomeados

Pode fazer isso:

void createUser(
  String id, {
  required String name,
}) {
}

Uso:

createUser(
  '1',
  name: 'Gustavo',
);
Cuidados importantes
1. Não abuse de muitos parâmetros

Mesmo sendo nomeados, muitos parâmetros ainda podem indicar problema.

2. Use required corretamente

Se a função precisa do valor:

required String name
3. Prefira valores padrão

✅:

bool enabled = true

Ao invés de:

bool? enabled
Quando usar parâmetros nomeados

✅ Ideal para:

muitas configurações
widgets Flutter
funções complexas
vários bools
APIs públicas
funções grandes
Quando posicionais podem ser melhores

Para funções simples e curtas:

sum(10, 20);

Seria exagero:

sum(a: 10, b: 20);
Regra prática
Use posicionais:
quando há poucos parâmetros
quando a ordem é óbvia
Use nomeados:
quando há muitos parâmetros
quando valores precisam ficar claros
quando existem muitos opcionais
Documentação oficial do Dart

Dart Named Parameters Documentation

Quais métodos existem para variáveis do tipo Function em dart? 

Em Dart, Function é um tipo que representa funções como objetos.

Exemplo:

void sayHello() {
  print('Olá');
}

Function fn = sayHello;

Apesar de Function ser um tipo válido, ele possui poucos métodos próprios. A maior parte do uso acontece através de:

chamada da função
tipagem
callbacks
funções anônimas
closures
Principal método: call()

Toda função em Dart possui o método call().

Exemplo
void greet(String name) {
  print('Olá $name');
}

Function fn = greet;

fn.call('Gustavo');

Equivale a:

fn('Gustavo');
Por que call() existe?

Porque funções em Dart são objetos.

Então:

fn('Gustavo');

na prática chama:

fn.call('Gustavo');
Métodos herdados de Object

Como Function é um objeto, também possui métodos herdados de Object.

toString()

Retorna representação textual.

print(fn.toString());
hashCode

Identificador hash do objeto.

print(fn.hashCode);
runtimeType

Mostra o tipo em runtime.

print(fn.runtimeType);
==

Compara referências.

print(fn1 == fn2);
Exemplo completo
void greet() {}

void main() {
  Function fn = greet;

  print(fn.runtimeType);

  print(fn.hashCode);

  print(fn.toString());

  fn.call();
}
O mais importante em funções NÃO são métodos

Na prática, o mais importante é entender:

funções como variáveis
callbacks
arrow functions
closures
higher-order functions
typedef
generics com funções
Exemplos importantes
Função anônima
final fn = () {
  print('Olá');
};
Arrow function
int square(int x) => x * x;
Callback
void execute(Function action) {
  action();
}
Typedef
typedef OnClick = void Function(String text);
Evite usar Function puro quando possível

❌:

void execute(Function fn) {
  fn();
}

Isso perde segurança de tipo.

Melhor abordagem

✅:

void execute(void Function() fn) {
  fn();
}

Ou:

void calculate(int Function(int a, int b) operation) {
}
Por que evitar Function genérico?

Porque ele aceita qualquer assinatura.

❌:

Function fn = (int x) {};

Depois:

fn();

Isso pode gerar erro em runtime.

Melhor prática

Prefira:

void Function()
String Function(int)
Future<void> Function()
typedef

ao invés de:

Function
Documentação oficial do Dart sobre funções

Dart Functions Documentation

Qual a diferença entre chamar minha função chamado olaMundo das seguintes formas “olaMundo” e “olaMundo()”. 

A diferença é MUITO importante em Dart.

olaMundo

Sem (), você está se referindo à função em si.

Ou seja:

a função como objeto
a referência da função
sem executar
olaMundo()

Com (), você EXECUTA a função.

Exemplo
void olaMundo() {
  print('Olá mundo');
}
1. Referência da função
print(olaMundo);

Saída parecida:

Closure: () => void

Aqui a função NÃO foi executada.

Você apenas pegou a referência dela.

2. Executando a função
olaMundo();

Saída:

Olá mundo

Agora ela foi chamada/executada.

Comparação visual
Código	O que acontece
olaMundo	referência da função
olaMundo()	executa a função
Analogia simples

Imagine:

olaMundo     = endereço da casa
olaMundo()   = entrar na casa
Isso é muito usado com callbacks

Exemplo:

void executar(Function fn) {
  fn();
}

Uso correto:

executar(olaMundo);

Aqui você passa a FUNÇÃO.

Se fizer isso:
executar(olaMundo());

Você executa a função ANTES de passar.

E isso normalmente gera erro.

Exemplo prático no Flutter

Muito comum:

✅:

ElevatedButton(
  onPressed: olaMundo,
)

Você passa a referência.

❌:

ElevatedButton(
  onPressed: olaMundo(),
)

Aqui a função executa imediatamente ao criar o widget.

Funções são objetos em Dart

Por isso você pode:

Function fn = olaMundo;

Depois:

fn();
Exemplo completo
void olaMundo() {
  print('Olá');
}

void main() {
  print(olaMundo);

  olaMundo();

  Function fn = olaMundo;

  fn();
}

Saída:

Closure: () => void
Olá
Olá
Regra prática
Sem ()

Use quando quiser:

passar a função
armazenar a função
usar callback
Com ()

Use quando quiser:

executar/chamar a função
Documentação oficial do Dart sobre funções

Dart Functions Documentation