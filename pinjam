#include <stdio.h>
#include <string.h>
#include <stdlib.h>

//pinjaman alat
void pinjamAlat(char username[]) {
FILE *fp = fopen("pinjam.txt", "a");
if (fp == NULL) {
    printf("file tidak bisa dibuka!\n");
    return;
}

int id, jumlah;

printf("Masukkan ID alat: ");
scanf("%d", &id);

printf("jumlah pinjam: ");
scanf("%d", &jumlah);

fprintf(fp, "%s,%d,%d\n", username, id, jumlah);
fclose(fp);
printf("alat berhasil dipinjam!\n");
}

//Lihat Pinjaman
void lihatPinjaman(char username[]) {
FILE *fp = fopen("pinjam.txt", "r");

if (fp == NULL) {
    printf("belum ada data pinjaman!\n");
    return;
}

char user[50];
int id, jumlah;

printf("\n=== Daftar Pinjaman ===\n");

while (fscanf(fp, "%[^,],%d,%d\n", user, &id, &jumlah) != EOF) {
    if (strcmp(user, username) == 0) {
        printf("ID Alat: %d, Jumlah: %d\n", id, jumlah);
    } 
}
fclose(fp);
}

//Kembalikan Alat
