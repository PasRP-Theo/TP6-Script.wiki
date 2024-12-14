```python
import argparse
import subprocess
import re
import sys


def run_traceroute(target, progressive, output_file):
    """Execute a traceroute command and process its output."""
    # Initialize the command for traceroute
    command = ["traceroute", target]

    # Open the output file if the option is provided
    file_handle = open(output_file, "w") if output_file else None

    try:
        # Run traceroute with subprocess.Popen to enable progressive output
        process = subprocess.Popen(command, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)

        print("Starting traceroute...\n")

        for line in iter(process.stdout.readline, ""):
            # Check if the line contains an IP address
            match = re.search(r"\((\d+\.\d+\.\d+\.\d+)\)", line)
            if match:
                ip = match.group(1)
                if progressive:
                    print(ip)  # Display IP progressively
                if file_handle:
                    file_handle.write(ip + "\n")

        process.stdout.close()
        process.wait()

        if not progressive:
            # Re-read output to show the full list at the end if not progressive
            print("\nTraceroute result:")
            if file_handle:
                with open(output_file, "r") as output:
                    for line in output:
                        print(line.strip())
            else:
                process = subprocess.run(command, stdout=subprocess.PIPE, text=True)
                print(process.stdout.strip())

    except FileNotFoundError:
        print("Error: traceroute command not found. Make sure it is installed on your system.")

    finally:
        if file_handle:
            file_handle.close()


def main():
    parser = argparse.ArgumentParser(description="Traceroute script with options for progressive output and file saving.")
    parser.add_argument("target", help="The target URL or IP address for traceroute.", nargs="?", default="8.8.8.8")
    parser.add_argument("-p", "--progressive", action="store_true", help="Display traceroute results progressively.")
    parser.add_argument("-o", "--output-file", help="Specify a file to save the traceroute results.")

    # Only modify sys.argv for tests in IDLE
    if len(sys.argv) == 1:  # No arguments provided
        print("No arguments provided. Using default values for testing in IDLE.\n")
        sys.argv = ["TP6.py", "example.com", "-p"]

    args = parser.parse_args()

    run_traceroute(args.target, args.progressive, args.output_file)


if __name__ == "__main__":
    main()
