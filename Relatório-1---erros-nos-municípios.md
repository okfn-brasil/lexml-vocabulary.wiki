
Ao todo 24 municípios a serem inclusos ou retificados.

name                      | state |   wdid    |                  lexlabel                   
--------------------------|-------|-----------|-------------------------------
Balneário Rincão          | SC    | Q2881477  | br;santa.catarina;balneario.rincao
Bataguaçu                 | MS    | Q1805582  | br;mato.grosso.sul;bataguacu
Campo Grande              | RN    | Q1802671  | br;rio.grande.norte;campo.grande
Florínea                  | SP    | Q1761119  | br;sao.paulo;florinea
Graccho Cardoso           | SE    | Q647366   | br;sergipe;graccho.cardoso
Joca Claudino             | PB    | Q2098422  | br;paraiba;joca.claudino
Luís Alves                | SC    | Q1784358  | br;santa.catarina;luis.alves
Luisiana                  | PR    | Q1804169  | br;parana;luisiana
Luisiânia                 | SP    | Q1761054  | br;sao.paulo;luisiania
Mogi Mirim                | SP    | Q600310   | br;sao.paulo;mogi.mirim
Mojuí dos Campos          | PA    | Q10331562 | br;para;mojui.campos
Passa-e-Fica              | RN    | Q772851   | br;rio.grande.norte;passa.e.fica
Pescaria Brava            | SC    | Q3136609  | br;santa.catarina;pescaria.brava
Poxoréu                   | MT    | Q1920318  | br;mato.grosso;poxoreu
Presidente Castelo Branco | SC    | Q1815669  | br;santa.catarina;presidente.castelo.branco
Retiro                    | PB    | Q11696566 | br;paraiba;retiro
Santana do Livramento     | RS    | Q917693   | br;rio.grande.sul;santana.livramento
São Bento de Pombal       | PB    | Q2009398  | br;paraiba;sao.bento.pombal
São Caetano               | PE    | Q777635   | br;pernambuco;sao.caetano
São Luís                  | RR    | Q1751337  | br;roraima;sao.luis
São Luís do Norte         | GO    | Q1805766  | br;goias;sao.luis.norte
São Luiz do Paraitinga    | SP    | Q1646919  | br;sao.paulo;sao.luiz.paraitinga
Serra Caiada              | RN    | Q2298053  | br;rio.grande.norte;serra.caiada
Tacima                    | PB    | Q1816133  | br;paraiba;tacima

A listagem acima foi obtida por comparação com o *dataset* https://github.com/datasets-br/city-codes 
A  verificação na base SQL foi realizada com o seguinte código:
```sql
SELECT * FROM tmpcsv_cities_wiki_lex WHERE lexlabel NOT IN (
  SELECT w.lexlabel  from tmpcsv_lexml_loc l INNER JOIN tmpcsv_cities_wiki_lex w ON w.lexlabel=l.about 
);
```
