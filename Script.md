```python
import argparse
import subprocess
import re
import sys


def run_traceroute(target, progressive, output_file):
    """Exécute une commande traceroute et traite sa sortie."""
    command = ["traceroute", target]

    file_handle = open(output_file, "w") if output_file else None

    try:
        process = subprocess.Popen(command, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)

        print("Démarrage de la commande traceroute...\n")

        for line in iter(process.stdout.readline, ""):
            match = re.search(r"\((\d+\.\d+\.\d+\.\d+)\)", line)
            if match:
                ip = match.group(1)
                if progressive:
                    print(ip)
                if file_handle:
                    file_handle.write(ip + "\n")

        process.stdout.close()
        process.wait()

        if not progressive:
            print("\nRésultat de traceroute :")
            if file_handle:
                with open(output_file, "r") as output:
                    for line in output:
                        print(line.strip())
            else:
                process = subprocess.run(command, stdout=subprocess.PIPE, text=True)
                print(process.stdout.strip())

    except FileNotFoundError:
        print("Erreur : commande traceroute introuvable. Assurez-vous qu'elle est installée sur votre système.")

    finally:
        if file_handle:
            file_handle.close()


def main():
    parser = argparse.ArgumentParser(description="Script traceroute avec options pour une sortie progressive et l'enregistrement dans un fichier.")
    parser.add_argument("target", help="L'URL ou l'adresse IP cible pour traceroute.", nargs="?", default="8.8.8.8")
    parser.add_argument("-p", "--progressive", action="store_true", help="Affiche les résultats de traceroute de manière progressive.")
    parser.add_argument("-o", "--output-file", help="Spécifie un fichier pour enregistrer les résultats de traceroute.")

    if len(sys.argv) == 1:
        print("Aucun argument fourni. Utilisation des valeurs par défaut pour les tests dans IDLE.\n")
        sys.argv = ["TP6.py", "example.com", "-p"]

    args = parser.parse_args()

    run_traceroute(args.target, args.progressive, args.output_file)


if __name__ == "__main__":
    main()
