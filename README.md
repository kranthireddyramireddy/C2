# C2
swap numbers
#include<stdio.h>
#include<stdlib.h>
int main(void){
    FILE *fp = fopen("kranthi.text", "W");
    if (!fp) {perror("fopen"); return 1;}
    fprintf(fp,"johnny johnny yes papa!!!!!!");
    fclose(fp);
    printf("the poem is transfered to kranthi.text");
    return 0;
}
