# Choices

Choose A or B... That's a question.

## Check

Text with more than 3 lines and the second line starting with `A` would be recognized as Choices.

```markdown
Example.  
A something   
B something
```

## Structure

Four fields:

- Question
- Options
- Answer
- Remark

The first line would be recognized as Question.

The following lines, with `ABCDEFGH...` ascending, would be recognized as options.

Then, the following line would be recognized as the answer.  
The rest would be recognized as the remark.

```markdown
Question.
A Option 1
B Option 2
C Option 3
AB
The rest is 
remark
multiple 
line supported
```

If you want to avoid a block being recognized as Choices, you can add a ` ` in the beginning.

```markdown
Question.
 Answer.
 Bbbb.
 CCCCC.
```

## Config

- Default Priority is 15.
- Note Type Name: `Choices`
