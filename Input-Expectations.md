# Input Expectations

## Credentials

Credentials are handled individually by modules. For instance, the `office365_api`
module expects values for the `--client-id` and `--client-secret` flags to support
authentication. Use the `--help` flag for each module to identify required arguments.

## Email Addresses, Subject, Body, etc.

The postage interface expects that a single CSV file containing all messages to
be provided, one for each row. The header file will be used to map back to the
message attributes defined in the module per the `--help` flag.

I know this sounds painful but consider using a tool like
[Parsuite](https://github.com/arch4ngel/parsuite) and the `templatizer`
module to generate the input file.

Let's say we have a CSV file (`inputs.csv`) that we'd like to translate
to a CSV file for Postage:

```
first_name,last_name,email
Bob,Green,bgreen@yahoo.com
Alice,Orange,aorange@yahoo.com
```

And here are the templates defined for use with the `templatizer` module
in Parsuite.

```
export subject_template="<<<:first_name:>>>, you should unquestionably click this link!"
export html_template='<p>Hello <<<:first_name:>>>, click this link! https://www.evil.com?uid=<<<:RAND1:>>></p>'
```

This command would compile the CSV file required for Postage:

```
python3.8 parsuite.py templatizer --csv-file inputs.csv \
    -tts "<<<:RAND1:>>>" "<<<:first_name:>>>" \
    "<<<:last_name:>>>" "<<<:email:>>>" \
    "Evil Bill" "sender@evil.com" \
    "$subject_template" "$html_template"
```
And the output would be:

```
b3a2652sK9,Bob,Green,bgreen@yahoo.com,"Bob, you should unquestionably click this link!","<p>Hello Bob, click this link! https://www.evil.com?uid=b3a2652sK9</p>"
y0gdPUvr9h,Alice,Orange,aorange@yahoo.com,"Alice, you should unquestionably click this link!","<p>Hello Alice, click this link! https://www.evil.com?uid=y0gdPUvr9h</p>"
```

Now we add a header to the file to make sure it can be used with
the desired module. Let's say we're using the O365 module, which
requires the following components: sender_name, sender_address,
recipient_name, recipient_address, subject, html_body

```
id,recipient_name,recipient_last_name,recipient_address,subject,html_body,sender_name,sender_address
b3a2652sK9,Bob,Green,bgreen@yahoo.com,Evil Bill,"Bob, you should unquestionably click this link!","<p>Hello Bob, click this link! https://www.evil.com?uid=b3a2652sK9</p>"
y0gdPUvr9h,Alice,Orange,aorange@yahoo.com,"Alice, you should unquestionably click this link!","<p>Hello Alice, click this link! https://www.evil.com?uid=y0gdPUvr9h</p>"
```

Now the `sender_name` and `sender_address` fields need to be added
to the records. Assuming the same are being used for each target,
then sed could be used. Assuming output from the previous command
was dumped to `output.csv`:

```
sed -i -r -e 's/.$/,"Evil Bob",bob@evil.com/' output.csv
```

Now the CSV fils is Postage ready!