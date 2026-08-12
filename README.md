# TeachableMachine
# Classificação de Uso de Touca com IA

## Sobre o projeto

O projeto possui duas classes:

* **Com touca** — identifica quando a pessoa está utilizando uma touca.
* **Sem touca** — identifica quando a pessoa não está utilizando uma touca.

## Modelo de Inteligência Artificial

O modelo foi treinado no **Teachable Machine**, utilizando imagens próprias coletadas para representar as duas classes.

Durante o treinamento foram utilizadas:

* **195 imagens** na classe `com touca`;
* **224 imagens** na classe `sem touca`.

Após o treinamento, o modelo foi testado utilizando a webcam.

## Modelo exportado

O modelo treinado foi criado e exportado pelo Google Teachable Machine.

**Link público do modelo:**
`(https://teachablemachine.withgoogle.com/models/w0rhEZB0y/)`

## Limitações

O modelo depende das imagens utilizadas durante o treinamento. Por isso, a precisão pode variar de acordo com fatores como:

* iluminação do ambiente;
* distância da câmera;
* posição da pessoa;
* qualidade da webcam;
* diferentes tipos e cores de touca;
* aparência do ambiente.

Apesar das limitações, não tive problemas em relação ao treinamento. O fundo que utilizei é branco e as diferenças entre as referências eram muito nítidas, então a IA conseguiu identificar sem dificuldades.

## Testes


**Prints**: <img width="1600" height="738" alt="4d491d47-cf95-4797-ba4b-ff2f24d8cded" src="https://github.com/user-attachments/assets/90184477-8c0a-4fe5-9682-b69f6c9925cb" />
<img width="1600" height="735" alt="4d345295-c17a-4ee1-b429-85d21d828c56" src="https://github.com/user-attachments/assets/f8c8115d-ca25-45fe-86e0-053efbf013ad" />


