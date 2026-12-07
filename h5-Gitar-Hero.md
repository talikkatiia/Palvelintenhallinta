# h5 Gitar Hero
## x) Lue ja tiivistä

Pro Git:
- Git on versionhallintajärjestelmä, joka tallentaa projektin eri versioita ja niiden muutoksia.
- Jokainen commit tallentaa projektin senhetkisen tilanteen
- Suurin osa Gitin toiminnoista tapahtuu omalla koneella.
- Gitissä kolme tiedostojen tilaa: (modified) tiedostoa on muokattu, (staged) muutokset on lisätty odottamaan seuraavaa committia, (committed) muutoksen on tallennettu Gitin paikalliseen tietokantaan.

git add --all
- Lisää kaikki muutokset valmisteltaviksi

git commit
- Tallentaa muutoksen omaan paikalliseen Git historiaan

git pull
- Hakee muiden tekemät muutokset palvelimelta

git push
- lähettää omat commitit palvelimelle


## a) Online

Luodaan uusi Github repo sunshine, johon lisäsin README ja lisenssiksi (GNU General Public License 3)

<img width="902" height="677" alt="image" src="https://github.com/user-attachments/assets/acdf271b-347b-45eb-a88c-168aea390566" />

## b) Dolly

Kloonasin sunshine repon virtuaalikoneelleni `git clone git@github.com:talikkatiia/sunshine.git` ja tein README tiedostoon muutoksia koneelta. 

<img width="741" height="362" alt="image" src="https://github.com/user-attachments/assets/d3644029-bc3d-4721-a4bf-3fdb4b4b9d16" />

Muutokset tulivat näkyviin githubiin.

<img width="337" height="185" alt="image" src="https://github.com/user-attachments/assets/dcdb1d3a-ff03-4ac1-b3a7-92b7e29ce76a" />

## c) Doh! 

Loin ensin turhan tiedoston `touch dumbfile` lisäsin muutoksen Gitiin `git add --all` tarkistin, että tiedosto lisätty staging alueelle `git status`. Tuhosin tämän muutoksen `git reset --hard` tämä palautti tiedostot viimeisimpään committiin ja poisti myös staging alueelle litäyty muutokset. Tarkistin lopputuloksen `git status` ja näkyi "nothing to commit, working tree clean"

<img width="542" height="342" alt="image" src="https://github.com/user-attachments/assets/daa4f989-7927-4b82-bd25-c1bcfe523004" />

## d) Tukki

Gitin logia tarkastelin `git log -p` se näyttää samalla mitä muutoksia olen tehnyt. Kuvassa näkyy date milloin muokkasin ja commit. Sekä sen, että muokkasin README.md tiedostoa poistin tekstin "test" ja lisäsin "testaus toimiiko :)". Myös author kohdassa nimeni ja sähköpostini näkyvät oikein.

<img width="607" height="435" alt="image" src="https://github.com/user-attachments/assets/64d3f8a6-0ea3-4b92-b73f-0f265da7eebb" />

## e) Gitanbile

Lisäsin ansible kansion versionhallintaan `git init` ja muutin portin 6379 -> porttiin 7777

<img width="205" height="35" alt="image" src="https://github.com/user-attachments/assets/76c0d06b-d245-4fdb-891b-83b92c493a70" />

<img width="191" height="35" alt="image" src="https://github.com/user-attachments/assets/0a8cac88-5386-41f3-b526-88b8cd3ef2de" />

Ajoin ansible playbookin, testasin `redis-cli -p 7777 ping`, että portti toimii tuli vastaus PONG. Tämän jälkeen tein commitin.

<img width="385" height="147" alt="image" src="https://github.com/user-attachments/assets/37a2bc90-8a81-4b05-a98b-8d7f80dcc945" />

<img width="806" height="101" alt="image" src="https://github.com/user-attachments/assets/d1742eab-ac1c-42cc-84d1-a79deadeb443" />

## Lähteet

Pro Git, 2ed: 1.3 Getting Started - What is Git? https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F 

Chacon, S. & Starub, B. (2014). Pro Git, 2nd Edition. Gitin perusteet ja versionhallinta https://git-scm.com/book/en/v2?utm_source=chatgpt.com 
