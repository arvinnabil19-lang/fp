#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int ambilKartu() {
    int kartu = rand() % 11 + 1;  // Angka 1-11
    return kartu;
}

void tentukanPemenang(int totalPemain, int totalDealer) {
    printf("\n=== HASIL AKHIR ===\n");
    printf("Total Pemain: %d\n", totalPemain);
    printf("Total Dealer: %d\n", totalDealer);

    if (totalPemain > 21) {
        printf("Kamu KALAH! (Bust)\n");
    } else if (totalDealer > 21) {
        printf("Dealer Bust! Kamu MENANG!\n");
    } else if (totalPemain > totalDealer) {
        printf("Kamu MENANG!\n");
    } else if (totalPemain < totalDealer) {
        printf("Kamu KALAH!\n");
    } else {
        printf("SERI!\n");
    }
}

int main() {
    int pemain = 0, dealer = 0, pilihan;
    srand(time(NULL));  

    pemain = ambilKartu() + ambilKartu();
    dealer = ambilKartu() + ambilKartu();

    printf("=== GAME BLACKJACK ALA ARVIN ===\n");
    printf("Kartu awal kamu: %d\n", pemain);
    printf("Salah satu kartu dealer: %d\n", dealer / 2); // hanya tampil sebagian

    do {
        printf("\n1. Hit (tambah kartu)");
        printf("\n2. Stand (berhenti)");
        printf("\nPilih aksi: ");
        scanf("%d", &pilihan);

        if (pilihan == 1) {
            int kartuBaru = ambilKartu();
            printf("Kartu baru kamu: %d\n", kartuBaru);
            pemain += kartuBaru;

            if (pemain > 21) {
                printf("Total kamu: %d (Bust!)\n", pemain);
                tentukanPemenang(pemain, dealer);
                return 0;  // langsung selesai
            } else {
                printf("Total kamu sekarang: %d\n", pemain);
            }
        }
    } while (pilihan != 2);

    while (dealer < 17) {
        int kartuBaru = ambilKartu();
        dealer += kartuBaru;
    }

    tentukanPemenang(pemain, dealer);
    return 0;
}
