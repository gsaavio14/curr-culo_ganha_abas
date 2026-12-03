import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}


const Color azulIfro = Color(0xFF0B3975);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: azulIfro,
        ).copyWith(primary: azulIfro),
        appBarTheme: const AppBarTheme(
          backgroundColor: azulIfro,
          foregroundColor: Colors.white,
        ),
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int _indice = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Meu currículo')),
     
      body: IndexedStack(
        index: _indice,
        children: const [PerfilPage(), ProjetosPage()],
      ),
      bottomNavigationBar: NavigationBar(
        selectedIndex: _indice,
        onDestinationSelected: (i) {
          setState(() {
            _indice = i;
          });
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.person_outline),
            selectedIcon: Icon(Icons.person),
            label: 'Perfil',
          ),
          NavigationDestination(
            icon: Icon(Icons.work_outline),
            selectedIcon: Icon(Icons.work),
            label: 'Projetos',
          ),
        ],
      ),
    );
  }
}

class PerfilPage extends StatefulWidget {
  const PerfilPage({super.key});

  @override
  State<PerfilPage> createState() => _PerfilPageState();
}

class _PerfilPageState extends State<PerfilPage> {
  bool _mostrarHabilidade = false;

  static const String _urlFoto =
      'https://upload.wikimedia.org/wikipedia/commons/9/92/LogoSantosFC.png';

  @override
  Widget build(BuildContext context) {
    final cor = Theme.of(context).colorScheme.primary;
    final tituloSecao = TextStyle(
      fontSize: 16,
      fontWeight: FontWeight.bold,
      color: cor,
    );

    return SingleChildScrollView(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
         
          CircleAvatar(
            radius: 48,
            backgroundColor: Colors.white,
            child: ClipOval(
              child: Image.network(
                _urlFoto,
                width: 96,
                height: 96,
                fit: BoxFit.contain,
                loadingBuilder: (context, child, progress) {
                  if (progress == null) return child;
                  return const SizedBox(
                    width: 96,
                    height: 96,
                    child: Center(child: CircularProgressIndicator()),
                  );
                },
                errorBuilder: (context, error, stackTrace) {
                  return const Icon(
                    Icons.person,
                    size: 64,
                    color: Color(0xFF546E7A),
                  );
                },
              ),
            ),
          ),
          const SizedBox(height: 16),
          const Text(
            'Gustavo Savio Almeida de Araújo Mori',
            style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
          ),
          const SizedBox(height: 4),
          const Row(
            children: [
              Icon(Icons.mail_outline, size: 20),
              SizedBox(width: 8),
              Text(
                'g.mori@estudante.ifro.edu.br',
                style: TextStyle(fontSize: 16),
              ),
            ],
          ),
          const SizedBox(height: 4),
          const Row(
            children: [
              Icon(Icons.phone, size: 20),
              SizedBox(width: 8),
              Text('(69) 99950-7690', style: TextStyle(fontSize: 16)),
            ],
          ),
          const SizedBox(height: 16),
          Text('Formação', style: tituloSecao),
          const SizedBox(height: 4),
          const Text(
            'Técnico em Informática - IFRO\n'
            'Cursando Análise e Desenvolvimento de Sistemas - IFRO',
            style: TextStyle(fontSize: 16),
          ),
          const SizedBox(height: 16),
          Text('Habilidades', style: tituloSecao),
          const SizedBox(height: 4),
          if (_mostrarHabilidade)
            const Text('TypeScript\nC#\nJava', style: TextStyle(fontSize: 16)),
          const SizedBox(height: 8),
          ElevatedButton(
            onPressed: () {
              setState(() {
                _mostrarHabilidade = !_mostrarHabilidade;
              });
            },
            child: const Text('Habilidade'),
          ),
        ],
      ),
    );
  }
}

class Projeto {
  final String titulo;
  final String descricao;
  final IconData icone;

  const Projeto(this.titulo, this.descricao, this.icone);
}

class ProjetosPage extends StatelessWidget {
  const ProjetosPage({super.key});

  static const List<Projeto> _projetos = [
    Projeto('App de currículo', 'Flutter', Icons.description),
    Projeto('Curtidas', 'setState', Icons.thumb_up),
    Projeto('Tema do IFRO', 'Cor azul', Icons.palette),
  ];

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      padding: const EdgeInsets.symmetric(vertical: 8),
      itemCount: _projetos.length,
      itemBuilder: (context, i) {
        final p = _projetos[i];
        return ListTile(
          leading: CircleAvatar(child: Icon(p.icone)),
          title: Text(
            p.titulo,
            style: const TextStyle(fontWeight: FontWeight.bold),
          ),
          subtitle: Text(p.descricao),
        );
      },
    );
  }
}
