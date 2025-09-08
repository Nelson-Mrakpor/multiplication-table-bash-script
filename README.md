# multiplication-table-bash-script
This project focuses of creating a Bash script that generates multiplication table for a number entered by the user. This project is intended to cover loops, handling user input, and applying conditional logic in Bash scripting.

## Creating the script
Open your Linux terminal and create a script named `multiplication-table.sh` save it and give `execute` permission as appropriate.

Open the script and enter the following code;

```bash
#!/bin/bash
# Multiplication Table Generator

while true; do
    # Step 1: Prompt for number
    read -p "Enter a number for the multiplication table: " num

    # Validate number (must be integer)
    if ! [[ "$num" =~ ^[0-9]+$ ]]; then
        echo "Invalid input. Please enter a valid number."
        continue
    fi

    # Step 2: Full or partial
    read -p "Do you want a full table or a partial table? (f/p): " choice

    if [ "$choice" = "p" ]; then
        read -p "Enter the starting number (1-10): " start
        read -p "Enter the ending number (1-10): " end

        # Step 3: Validate range
        if [ "$start" -lt 1 ] || [ "$end" -gt 10 ] || [ "$start" -gt "$end" ]; then
            echo "Invalid range. Showing full table instead."
            start=1
            end=10
        fi
    else
        start=1
        end=10
    fi

    # Step 4: Ascending or descending
    read -p "Do you want the table in ascending or descending order? (a/d): " order

    echo "Multiplication table for $num:"

    if [ "$order" = "d" ]; then
        for (( i=end; i>=start; i-- )); do
            echo "$num x $i = $((num * i))"
        done
    else
        for i in $(seq $start $end); do
            echo "$num x $i = $((num * i))"
        done
    fi

    # Step 5: Repeat?
    read -p "Do you want to generate another table? (y/n): " again
    if [ "$again" != "y" ]; then
        break
    fi
done
```

## Steps Covered

1. Prompt the user to enter a number.  
2. Ask whether they want a **full table (1–10)** or a **partial table (user-defined range)**.  
3. If partial, prompt for a start and end number.  
4. Validate the input. If invalid, show the full table instead.  
5. Ask if the output should be **ascending or descending**.  
6. Display the table using both **list-style loop** and **C-style loop**.  
7. Provide clear formatting.  
8. Allow repeating the process without restarting the script.

## Running the script
Once the script has been successfully saved, do a sample run, enter 5, and type 'p' for partial table, type 2 for starting number and 7 for ending number and 'a' for ascending.

![Partial table](partial-table.png)

After successfully displaying the partial script type 'y' for yes when asked to generate another table, when asked for a number type 7, 'f' for full table and 'd' for descending.

![Full table](full-table.png)

Now lets demonstrate how our script responds to an invalid input;

![invalid input](invalid-input.png)

## Conclusion

This project demonstrates how simple Bash scripting concepts—such as loops, conditional logic, and user input handling—can be combined to create an interactive and practical tool. By building this multiplication table generator, you gain hands-on experience with validating input, formatting output, and controlling program flow.  

The script can be further extended with more features, but even in its current form it is a solid example of writing clear, reusable, and user-friendly shell scripts.
