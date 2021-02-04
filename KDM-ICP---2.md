## 1.Download the source code from the following link and make sure you can run it and understand it.

Answer: 
The source code provided in the above question made us understand the use of APIs like StanfordCoreNLP and to use the API for pre-processing the data.


## 2.For this ICP, use the input text below and generate the following NLP tasks using the python libraries (nltk, genism, textbolb,  etc)Note:  For this task don’t use the CoreNLP API, but use the python libraries. Input: ‘Xi Jinping is a Chinese politician who has served as General Secretary of the Chinese Communist Party (CCP) and Chairman of the Central Military Commission (CMC) since 2012, and President of the People's Republic of China (PRC) since 2013. He has been the paramount leader of China, the most prominent political leader in the country, since 2012. The son of Chinese Communist veteran Xi Zhongxun, he was exiled to rural Yanchuan County as a teenager following his father's purge during the Cultural Revolutionandlived in a cave in the village of Liangjiahe, where he joined the CCP and worked as the party secretary.’

Answer: 
The assignment encompassed performing the following task on the given input text:

NLP Tasks:
a.Part-of-speech (POS) tagger
b.Named entity recognizer (NER)
c.Co-reference resolution
d.Lemmatization
e.Parsing

## a) Part-of-speech 

The pos tagger is used to understand and marking the words in the input text and marking the word based on the corresponding part of the speech. This defines the relations of the adjecent words in the text. 

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%205%20POS%20Tagger.JPG?raw=true "POS Tagging")

## Source code snippet: 

nltk.download('averaged_perceptron_tagger')

def get_pos_tags(words):
    tags=[]
    for word in words:
        tags.append(nltk.pos_tag([word]))
    print(tags)
    return tags
## Result Snippet: 
sample_tags = get_pos_tags(sample_words)

[[('Xi', 'NN')], [('Jinping', 'VBG')], [('is', 'VBZ')], [('a', 'DT')], [('Chinese', 'JJ')], [('politician', 'NN')], [('who', 'WP')], [('has', 'VBZ')], [('served', 'VBD')], [('as', 'IN')]

## b) Named entity recognizer (NER)
 NER is a useful tool to understand the entities being addressed in a sentence. It identifies the person, location, time, organisation, country etc.

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%203%20Name%20entity%20Recognition%20NER.JPG?raw=true "NER")

## Source Code Snippet: 
import spacy

## Download a spacy model for processing English
nlp = spacy.load("en_core_web_sm")


## Display the entities found by the model, and the type of each.
print('{:<12}  {:}\n'.format('Entity', 'Type'))

## For each entity found...
for ent in doc.ents:
    
    ## Print the entity text `ent.text` and its label `ent.label_`.
    print('{:<12}  {:}'.format(ent.text, ent.label_))

## Result Snippet:
Entity        Type

Xi Jinping    PERSON
Chinese       NORP
the Chinese Communist Party  ORG
CCP           ORG
the Central Military Commission  ORG
2012          DATE
the People's Republic of China  GPE
PRC           GPE
2013          DATE
China         GPE
2012          DATE
Chinese       NORP
Communist     NORP
Xi Zhongxun   PERSON
Yanchuan County  GPE
the Cultural Revolutionandlived  EVENT
Liangjiahe    GPE
CCP           ORG

## c. Coreference resolution
Coreference Resolution is essential in identifying the different pronouns in the sentences are referring to which identity or person in the given text data. I machine learning this plays a very important role to summarize a huge text data which would be referring to an individual by using different pronouns. 

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%207%20Coreference%20Resolution%201.JPG?raw=true "Coreference Resolution")

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%207%20Coreference%20Resolution.JPG?raw=true "Coreference Resolution")

## d. Lemmatization
Lemmatization is used to get the lemma or the root word. It is produced by Lemmatizers it doesn't truncate the word as seen in stemming but preserves the context of the word

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%202%20Tokenization%20and%20lemmatization.JPG?raw=true "Lemmatization") 

## Code Snippet:
##import the libraries
from spacy.lemmatizer import Lemmatizer
from spacy.lookups import Lookups

##lemmatization
doc = nlp("Xi Jinping is a Chinese politician who has served as General Secretary of the Chinese Communist Party (CCP) and Chairman of the Central Military Commission (CMC) since 2012, and President of the People's Republic of China (PRC) since 2013. He has been the paramount leader of China, the most prominent political leader in the country, since 2012. The son of Chinese Communist veteran Xi Zhongxun, he was exiled to rural Yanchuan County as a teenager following his father's purge during the Cultural Revolutionandlived in a cave in the village of Liangjiahe, where he joined the CCP and worked as the party secretary.")
for word in doc:
    print(word.text, "=>", word.lemma_)

## Result Snippet:
he => -PRON-
was => be
exiled => exile
to => to
rural => rural
Yanchuan => Yanchuan
County => County
as => as
a => a
teenager => teenager
following => follow
his => -PRON-
father => father
's => 's
purge => purge
during => during

## e. Parsing
Parsing helps in deriving the syntactic structure of the sentence. 

![Alt text](https://github.com/devnac221990/KDM---2/blob/main/Documentation/Screenshots/SS%206%20Text%20Parsing.JPG?raw=true "Text Parsing") 

## Code Snippet:
from textblob import TextBlob
b = TextBlob("Xi Jinping is a Chinese politician who has served as General Secretary of the Chinese Communist Party (CCP) and Chairman of the Central Military Commission (CMC) since 2012, and President of the People's Republic of China (PRC) since 2013. He has been the paramount leader of China, the most prominent political leader in the country, since 2012. The son of Chinese Communist veteran Xi Zhongxun, he was exiled to rural Yanchuan County as a teenager following his father's purge during the Cultural Revolution and lived in a cave in the village of Liangjiahe, where he joined the CCP and worked as the party secretary.")
print(b.parse())

## Result Snippet:
Xi/NNP/B-NP/O Jinping/NNP/I-NP/O is/VBZ/B-VP/O a/DT/B-NP/O Chinese/JJ/I-NP/O politician/NN/I-NP/O who/WP/O/O has/VBZ/B-VP/O served/VBN/I-VP/O as/IN/B-PP/B-PNP General/NNP/B-NP/I-PNP Secretary/NNP/I-NP/I-PNP of/IN/B-PP/B-PNP the/DT/B-NP/I-PNP Chinese/JJ/I-NP/I-PNP Communist/NNP/I-NP/I-PNP Party/NNP/I-NP/I-PNP (/(/O/O CCP/NN/B-NP/O )/)/O/O and/CC/O/O Chairman/NNP/B-NP/O of/IN/B-PP/B-PNP the/DT/B-NP/I-PNP Central/NNP/I-NP/I-PNP Military/NNP/I-NP/I-PNP Commission/NNP/I-NP/I-PNP (/(/O/O CMC/NN/B-NP/O )/)/O/O since/IN/B-PP/O 2012/CD/O/O ,/,/O/O and/CC/O/O President/NNP/B-NP/O of/IN/B-PP/B-PNP the/DT/B-NP/I-PNP People/NNS/I-NP/I-PNP '/POS/O/O s/PRP/B-NP/O Republic/NNP/I-NP/O of/IN/B-PP/B-PNP China/NNP/B-NP/I-PNP (/(/O/O PRC/NNP/B-NP/O )/)/O/O since/IN/B-PP/O 2013/CD/O/O ././O/O
He/PRP/B-NP/O has/VBZ/B-VP/O been/VBN/I-VP/O the/DT/B-NP/O paramount/JJ/I-NP/O leader/NN/I-NP/O of/IN/B-PP/B-PNP China/NNP/B-NP/I-PNP ,/,/O/O the/DT/B-NP/O most/RBS/I-NP/O prominent/JJ/I-NP/O political/JJ/I-NP/O leader/NN/I-NP/O in/IN/B-PP/B-PNP the/DT/B-NP/I-PNP country/NN/I-NP/I-PNP ,/,/O/O since/IN/B-PP/O 2012/CD/O/O ././O/O
The/DT/B-NP/O son/NN/I-NP/O of/IN/B-PP/B-PNP Chinese/JJ/B-NP/I-PNP Communist/NNP/I-NP/I-PNP veteran/NN/I-NP/I-PNP Xi/NNP/I-NP/I-PNP Zhongxun/NNP/I-NP/I-PNP ,/,/O/O he/PRP/B-NP/O was/VBD/B-VP/O exiled/VBN/I-VP/O to/TO/B-PP/B-PNP rural/JJ/B-NP/I-PNP Yanchuan/NNP/I-NP/I-PNP County/NNP/I-NP/I-PNP as/IN/B-PP/B-PNP a/DT/B-NP/I-PNP teenager/NN/I-NP/I-PNP following/VBG/B-VP/I-PNP his/PRP$/B-NP/I-PNP father/NN/I-NP/I-PNP '/POS/O/O s/PRP/B-NP/O purge/NN/I-NP/O during/IN/B-PP/B-PNP the/DT/B-NP/I-PNP Cultural/NNP/I-NP/I-PNP Revolution/NNP/I-NP/I-PNP and/CC/O/O lived/VBD/B-VP/O in/IN/B-PP/B-PNP a/DT/B-NP/I-PNP cave/NN/I-NP/I-PNP in/IN/B-PP/B-PNP the/DT/B-NP/I-PNP village/NN/I-NP/I-PNP of/IN/B-PP/B-PNP Liangjiahe/NNP/B-NP/I-PNP ,/,/O/O where/WRB/B-ADVP/O he/PRP/B-NP/O joined/VBD/B-VP/O the/DT/B-NP/O CCP/NN/I-NP/O and/CC/O/O worked/VBD/B-VP/O as/IN/B-PP/B-PNP the/DT/B-NP/I-PNP party/NN/I-NP/I-PNP secretary/NN/I-NP/I-PNP ././O/O




 
