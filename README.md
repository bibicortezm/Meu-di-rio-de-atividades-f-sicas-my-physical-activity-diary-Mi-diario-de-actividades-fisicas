# Meu-di-rio-de-atividades-f-sicas-my-physical-activity-diary-Mi-diario-de-actividades-fisicas
Programa em C que faz o registro de exercícios diários semanais, permite consultar e destaca o dia com mais atividades e com menu interativo
#include <stdio.h>
#define DIAS_SEMANA 7

int main() {
    char nomesDiasPt[DIAS_SEMANA][10] = {"Segunda", "Terca", "Quarta", "Quinta", "Sexta", "Sábado", "Domingo"};
    char nomesDiasEn[DIAS_SEMANA][10] = {"Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"};
    char nomesDiasEs[DIAS_SEMANA][10] = {"Lunes", "Martes", "Miercoles", "Jueves", "Viernes", "Sabado", "Domingo"};
    int exercicios[DIAS_SEMANA] = {0};
    int opcao, dia, i, maior, indiceTopDay, idioma = 1; 

    printf("===============================================================\n");
    printf("Selecione o idioma / Select the language / Selecciona el idioma\n");
    printf("1 - eh brasil porra\n");
    printf("2 - american english for dummies\n");
    printf("3 - Espanolito memes\n");
    printf("Escolha / Choose / Selecciona: ");
    scanf("%d", &idioma);

    if(idioma == 2) {
        printf("===============================================\n");
        printf("WEEKLY PHYSICAL ACTIVITY ROUTINE\n");
        printf("This program lets you record the\n");
        printf("exercises daily (Mon-Sun), consult\n");
        printf("your weekly report and discover the 'Top Day'.\n");
        printf("================================================\n");
    } else if(idioma == 3) {
        printf("===============================================\n");
        printf("RUTINA SEMANAL DE ACTIVIDAD FISICA\n");
        printf("Este programa te permite registrar la cantidad\n");
        printf("de ejercicios realizados diariamente (lun-dom),\n");
        printf("consultar tu informe semanal y descubrir el 'Top Day'.\n");
        printf("===============================================\n");
    } else {
        idioma = 1; 
        printf("===============================================\n");
        printf("ROTINA DE ATIVIDADE FISICA SEMANAL\n");
        printf("Este programa permite registrar a quantidade\n");
        printf("de exercicios praticados diariamente (seg. a dom.),\n");
        printf("consultar seu relatorio semanal e descobrir o 'Top Day'.\n");
        printf("===============================================\n");
    }
    while(1) {
        if(idioma == 2) {
            printf("\nMENU:\n");
            printf("1 - Register exercises of the day\n");
            printf("2 - Weekly report\n");
            printf("3 - Discover Top Day\n");
            printf("4 - Exit\n");
            printf("Option: ");
        } else if(idioma == 3) {
            printf("\nMENU:\n");
            printf("1 - Registrar ejercicios del dia\n");
            printf("2 - Consultar informe semanal\n");
            printf("3 - Descubrir Top Day\n");
            printf("4 - Salir\n");
            printf("Opcion: ");
        } else {
            printf("\nMENU:\n");
            printf("1 - Registrar exercicios do dia\n");
            printf("2 - Consultar relatorio semanal\n");
            printf("3 - Descobrir Top Day\n");
            printf("4 - Sair\n");
            printf("Escolha uma opcao: ");
        }
        scanf("%d", &opcao);

        if(opcao == 1) {
            if(idioma == 2) {
                printf("\nWhich day?\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%d - %s\n", i+1, nomesDiasEn[i]);
                printf("Enter day number (1-7): ");
            } else if(idioma == 3) {
                printf("\n¿En qué día?\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%d - %s\n", i+1, nomesDiasEs[i]);
                printf("Introduce el número del día (1-7): ");
            } else {
                printf("\nQual o dia da semana?\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%d - %s\n", i+1, nomesDiasPt[i]);
                printf("Digite o numero do dia (1 a 7): ");
            }
            scanf("%d", &dia);
            if(dia < 1 || dia > 7) {
                if(idioma == 2) printf("Wrong day! Try again.\n");
                else if(idioma == 3) printf("¡Dia invalido! Intentalo de nuevo.\n");
                else printf("Dia invalido. Tente novamente!\n");
            } else {
                if(idioma == 2)
                    printf("Enter number of exercises for %s: ", nomesDiasEn[dia-1]);
                else if(idioma == 3)
                    printf("Informe la cantidad de ejercicios realizados en %s: ", nomesDiasEs[dia-1]);
                else
                    printf("Informe a quantidade de exercicios realizados em %s: ", nomesDiasPt[dia-1]);
                int temp;
                scanf("%d", &temp);
                if(temp < 0) {
                    if(idioma == 2) printf("Invalid value! Use a positive number.\n");
                    else if(idioma == 3) printf("¡Cantidad invalida! Usa un numero positivo.\n");
                    else printf("Quantidade invalida! Use um valor positivo.\n");
                } else {
                    exercicios[dia-1] = temp;
                    if(idioma == 2) printf("Registered successfully!\n");
                    else if(idioma == 3) printf("¡Registro realizado con exito!\n");
                    else printf("Registro realizado com sucesso!\n");
                }
            }
        }
        else if(opcao == 2) {
            if(idioma == 2) {
                printf("\nWEEKLY REPORT:\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%s: %d exercises\n", nomesDiasEn[i], exercicios[i]);
            } else if(idioma == 3) {
                printf("\nINFORME SEMANAL DE EJERCICIOS:\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%s: %d ejercicios\n", nomesDiasEs[i], exercicios[i]);
            } else {
                printf("\nRELATORIO SEMANAL DE EXERCICIOS:\n");
                for(i = 0; i < DIAS_SEMANA; i++)
                    printf("%s: %d exercicios\n", nomesDiasPt[i], exercicios[i]);
            }
        }
        else if(opcao == 3) {
            maior = exercicios[0];
            indiceTopDay = 0;
            for(i = 1; i < DIAS_SEMANA; i++) {
                if(exercicios[i] > maior) {
                    maior = exercicios[i];
                    indiceTopDay = i;
                }
            }
            if(idioma == 2) {
                printf("\n>>> TOP DAY <<<\n");
                printf("The day with most exercises was: %s (%d exercises)\n", nomesDiasEn[indiceTopDay], maior);
            } else if(idioma == 3) {
                printf("\n>>> TOP DAY <<<\n");
                printf("El dia con mas ejercicios fue: %s (%d ejercicios)\n", nomesDiasEs[indiceTopDay], maior);
            } else {
                printf("\n>>> TOP DAY <<<\n");
                printf("O dia com mais exercicios foi: %s (%d exercicios)\n", nomesDiasPt[indiceTopDay], maior);
            }
        }
        else if(opcao == 4) {
            if(idioma == 2)
                printf("\nThanks for using the program!\nHave a nice practice!\n");
            else if(idioma == 3)
                printf("\n¡Gracias por utilizar el programa!\n¡Que tenga un buen entrenamiento!\n");
            else
                printf("\nMuito obrigado por utilizar o programa!\nTenha um bom treino!\n");
            break;
        }
        else {
            if(idioma == 2)
                printf("Invalid option! Choose a valid menu option.\n");
            else if(idioma == 3)
                printf("¡Opcion no valida! Elige una opcion del menu.\n");
            else
                printf("Opcao invalida! Digite uma escolha do menu.\n");
        }
    }

    return 0;
}
