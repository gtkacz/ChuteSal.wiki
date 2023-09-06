### NOTA: Precisa-se que tenha Python >= 3.8 (recomendado 3.11). Também é recomendado que se use um ambiente virtual.

# Criação das tabelas:
- Abra um terminal dentro do repositório clonado, e rode o seguinte:
```shell
pip install -r requirements.txt
python manage.py migrate
```

# Inserção dos dados de exemplo:
- Abra um terminal dentro do repositório clonado após rodar os comandos acima, e rode o seguinte:
```shell
python manage.py shell_plus
```
- Dentro do novo terminal, rode os comandos a seguir, nesta ordem:
```py
Unidade.objects.create(nome='Renascenca', endereco='Rua Tagipuru, 1060')
Unidade.objects.create(nome='Bandeirantes', endereco='Rua Apiacas, 279')
Funcionario.objects.create(nome='Vitor', is_cup_manager=True, unidade=Unidade.objects.get(nome='Renascenca'))
Funcionario.objects.create(nome='Lorenzo', is_cup_manager=True, unidade=Unidade.objects.get(nome='Bandeirantes'))
Quadra.objects.create(nome='#1', unidade=Unidade.objects.get(nome='Renascenca'))
Quadra.objects.create(nome='#2', unidade=Unidade.objects.get(nome='Renascenca'))
Quadra.objects.create(nome='#3', unidade=Unidade.objects.get(nome='Renascenca'))
Quadra.objects.create(nome='Vermelho', unidade=Unidade.objects.get(nome='Bandeirantes'))
Quadra.objects.create(nome='Verde', unidade=Unidade.objects.get(nome='Bandeirantes'))
Quadra.objects.create(nome='Azul', unidade=Unidade.objects.get(nome='Bandeirantes'))
Campeonato.objects.create(nome='Varzileirão', unidade=Unidade.objects.get(nome='Renascenca'), periodo_inscricao_comeco='2023-08-01', periodo_inscricao_fim='2023-08-10', data_inicio_divulgacao='2023-06-01', periodo_jogos_comeco='2023-09-01', periodo_jogos_fim='2023-10-01', cup_manager=Funcionario.objects.get(nome='Vitor'))
Campeonato.objects.create(nome='Xempions Ligui', unidade=Unidade.objects.get(nome='Bandeirantes'), periodo_inscricao_comeco='2023-08-01', periodo_inscricao_fim='2023-08-10', data_inicio_divulgacao='2023-06-01', periodo_jogos_comeco='2023-09-01', periodo_jogos_fim='2023-10-01', cup_manager=Funcionario.objects.get(nome='Lorenzo'))
Time.objects.create(nome='Tartarugas Ninja', campeonato=Campeonato.objects.get(nome='Varzileirão'))
Time.objects.create(nome='Jovens Titãs', campeonato=Campeonato.objects.get(nome='Varzileirão'))
Time.objects.create(nome='Luz da Tempestade', campeonato=Campeonato.objects.get(nome='Xempions Ligui'))
Time.objects.create(nome='Irmãos de Ferro', campeonato=Campeonato.objects.get(nome='Xempions Ligui'))
Jogador.objects.create(nome='Leonardo', data_nascimento='2001-01-01', time=Time.objects.get(nome='Tartarugas Ninja'))
Jogador.objects.create(nome='Rafael', data_nascimento='2001-01-01', time=Time.objects.get(nome='Tartarugas Ninja'))
Jogador.objects.create(nome='Eduardo', data_nascimento='2001-01-01', time=Time.objects.get(nome='Irmãos de Ferro'))
Jogador.objects.create(nome='Alfonso', data_nascimento='2001-01-01', time=Time.objects.get(nome='Irmãos de Ferro'))
Jogador.objects.create(nome='Ricardo', data_nascimento='2001-01-01', time=Time.objects.get(nome='Jovens Titãs'))
Jogador.objects.create(nome='Vitor', data_nascimento='2001-01-01', time=Time.objects.get(nome='Jovens Titãs'))
Jogador.objects.create(nome='Dalinar', data_nascimento='2001-01-01', time=Time.objects.get(nome='Luz da Tempestade'))
Jogador.objects.create(nome='Kaladin', data_nascimento='2001-01-01', time=Time.objects.get(nome='Luz da Tempestade'))
Jogo.objects.create(campeonato=Campeonato.objects.get(nome='Varzileirão'), time1=Time.objects.get(nome='Tartarugas Ninja'), time2=Time.objects.get(nome='Jovens Titãs'), data=timezone.now().date(), horario='12:00:00')
Jogo.objects.create(campeonato=Campeonato.objects.get(nome='Xempions Ligui'), time1=Time.objects.get(nome='Irmãos de Ferro'), time2=Time.objects.get(nome='Luz da Tempestade'), data=timezone.now().date(), horario='09:00:00')
```