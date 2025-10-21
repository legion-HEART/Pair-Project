# Pair-Project
软件作业三
import argparse
import random
import os
import re
from fractions import Fraction
from collections import defaultdict
import sys

class ExpressionNode:
    def __init__(self, value=None, operator=None, left=None, right=None):
        self.value = value  # For leaf nodes (Fraction)
        self.operator = operator  # For operator nodes
        self.left = left
        self.right = right
    
    def is_leaf(self):
        return self.value is not None
    
    def evaluate(self):
        if self.is_leaf():
            return self.value
        
        left_val = self.left.evaluate()
        right_val = self.right.evaluate()
        
        if self.operator == '+':
            return left_val + right_val
        elif self.operator == '-':
            return left_val - right_val
        elif self.operator == '×':
            return left_val * right_val
        elif self.operator == '÷':
            return left_val / right_val
    
    def to_string(self, parent_precedence=0, is_left=False):
        if self.is_leaf():
            return self.format_fraction(self.value)
        
        precedence = {'+': 1, '-': 1, '×': 2, '÷': 2}
        current_precedence = precedence[self.operator]
        
        left_str = self.left.to_string(current_precedence, True)
        right_str = self.right.to_string(current_precedence, False)
        
        # Add parentheses based on operator precedence
        need_parentheses = (current_precedence < parent_precedence or 
                           (current_precedence == parent_precedence and not is_left and 
                            self.operator in ['-', '÷']))
        
        s = f"{left_str} {self.operator} {right_str}"
        return f"({s})" if need_parentheses else s
    
    def format_fraction(self, fraction):
        if fraction.denominator == 1:
            return str(fraction.numerator)
        
        whole = fraction.numerator // fraction.denominator
        remainder = fraction.numerator % fraction.denominator
        
        if whole == 0:
            return f"{remainder}/{fraction.denominator}"
        elif remainder == 0:
            return str(whole)
        else:
            return f"{whole}'{remainder}/{fraction.denominator}"
    
    def canonical_key(self):
        """Generate a canonical representation for deduplication"""
        if self.is_leaf():
            return str(self.value)
        
        left_key = self.left.canonical_key()
        right_key = self.right.canonical_key()
        
        # For commutative operators, sort the keys
        if self.operator in ['+', '×']:
            keys = sorted([left_key, right_key])
            return f"{self.operator}({keys[0]},{keys[1]})"
        else:
            return f"{self.operator}({left_key},{right_key})"

class ExpressionGenerator:
    def __init__(self, range_max):
        self.range_max = range_max
        self.used_keys = set()
    
    def generate_number(self):
        """Generate a number (natural or fraction) within range"""
        # Guard against small range_max values
        if self.range_max <= 1:
            return Fraction(0)

        if random.random() < 0.3:  # 30% chance to generate fraction
            max_den = max(2, self.range_max - 1)
            denominator = random.randint(2, max_den)
            numerator = random.randint(1, denominator - 1)
            return Fraction(numerator, denominator)
        else:
            max_int = max(0, self.range_max - 1)
            return Fraction(random.randint(0, max_int))
    
    def generate_expression(self, max_ops=3):
        """Generate a valid expression tree"""
        num_ops = random.randint(1, max_ops)
        return self._generate_subtree(num_ops)
    
    def _generate_subtree(self, ops_left):
        if ops_left == 0:
            return ExpressionNode(value=self.generate_number())
        
        # Distribute operations between left and right subtrees
        left_ops = random.randint(0, ops_left - 1)
        right_ops = ops_left - 1 - left_ops
        
        while True:
            left = self._generate_subtree(left_ops)
            right = self._generate_subtree(right_ops)
            
            # Choose operator, avoiding division if it would create improper fraction
            operators = ['+', '-', '×', '÷']
            op = random.choice(operators)
            
            # Validate expression constraints
            if op == '-' and left.evaluate() < right.evaluate():
                continue  # Skip negative results
                
            if op == '÷':
                # Ensure division results in proper fraction
                if right.evaluate() == 0:
                    continue  # Skip division by zero
                if left.evaluate() >= right.evaluate():
                    continue  # Skip improper fractions
                    
            node = ExpressionNode(operator=op, left=left, right=right)
            
            # Check for duplicates using canonical key
            key = node.canonical_key()
            if key in self.used_keys:
                continue
                
            self.used_keys.add(key)
            return node

def generate_exercises(n, range_max):
    generator = ExpressionGenerator(range_max)
    exercises = []
    answers = []
    
    for _ in range(n):
        expr = generator.generate_expression()
        exercises.append(f"{expr.to_string()} =")
        answers.append(expr.format_fraction(expr.evaluate()))
    
    # Write to files on Desktop
    ex_path = os.path.join(get_desktop_path(), "Exercises.txt")
    ans_path = os.path.join(get_desktop_path(), "Answers.txt")

    with open(ex_path, "w", encoding="utf-8") as ex_file:
        ex_file.write("\n".join(exercises))

    with open(ans_path, "w", encoding="utf-8") as ans_file:
        ans_file.write("\n".join(answers))

def grade_exercises(exercise_file, answer_file):
    correct = []
    wrong = []
    
    # Resolve paths: if relative, assume files are on Desktop
    if not os.path.isabs(exercise_file):
        exercise_file = os.path.join(get_desktop_path(), exercise_file)
    if not os.path.isabs(answer_file):
        answer_file = os.path.join(get_desktop_path(), answer_file)

    # Read exercises and answers
    with open(exercise_file, "r", encoding="utf-8") as ex_file:
        exercises = ex_file.read().splitlines()

    with open(answer_file, "r", encoding="utf-8") as ans_file:
        answers = ans_file.read().splitlines()
    
    # Grade each exercise
    for i, (ex, ans) in enumerate(zip(exercises, answers), 1):
        # Extract expression (remove "=")
        expr_str = ex.split("=")[0].strip()
        
        try:
            # Parse and evaluate expression
            expr = parse_expression(expr_str)
            result = expr.format_fraction(expr.evaluate())
            
            if result == ans:
                correct.append(i)
            else:
                wrong.append(i)
        except Exception:
            wrong.append(i)
    
    # Write grading results to Desktop
    grade_path = os.path.join(get_desktop_path(), "Grade.txt")
    with open(grade_path, "w", encoding="utf-8") as grade_file:
        grade_file.write(f"Correct: {len(correct)} ({', '.join(map(str, correct))})\n")
        grade_file.write(f"Wrong: {len(wrong)} ({', '.join(map(str, wrong))})\n")

    return grade_path


def get_desktop_path():
    """Get the current user's Desktop path on Windows (fallback to current dir)."""
    try:
        # Use USERPROFILE environment variable
        userprofile = os.environ.get('USERPROFILE')
        if userprofile:
            desktop = os.path.join(userprofile, 'Desktop')
            if os.path.isdir(desktop):
                return desktop
    except Exception:
        pass

    # Fallback
    return os.getcwd()

def parse_expression(expr_str):
    """Parse string expression into ExpressionNode (simplified)"""
    # Use shunting-yard algorithm to parse infix expressions with parentheses
    # Support tokens: mixed fractions like 1'1/2, fractions like 3/4, integers, + - × ÷ and parentheses
    token_re = re.compile(r"\d+'\d+/\d+|\d+/\d+|\d+|[+\-×÷()]")
    tokens = token_re.findall(expr_str)

    if not tokens:
        raise ValueError("Empty expression")

    precedence = {'+': 1, '-': 1, '×': 2, '÷': 2}
    operators = set(precedence.keys())

    # Shunting-yard: infix -> postfix
    output_queue = []
    op_stack = []

    for token in tokens:
        if re.fullmatch(r"\d+'\d+/\d+|\d+/\d+|\d+", token):
            output_queue.append(token)
        elif token in operators:
            while (op_stack and op_stack[-1] in operators and
                   precedence[op_stack[-1]] >= precedence[token]):
                output_queue.append(op_stack.pop())
            op_stack.append(token)
        elif token == '(':
            op_stack.append(token)
        elif token == ')':
            while op_stack and op_stack[-1] != '(':
                output_queue.append(op_stack.pop())
            if not op_stack or op_stack[-1] != '(':
                raise ValueError("Mismatched parentheses")
            op_stack.pop()
        else:
            raise ValueError(f"Unknown token: {token}")

    while op_stack:
        op = op_stack.pop()
        if op in ('(', ')'):
            raise ValueError("Mismatched parentheses")
        output_queue.append(op)

    # Build expression tree from postfix
    stack = []
    for token in output_queue:
        if token in operators:
            if len(stack) < 2:
                raise ValueError("Invalid expression structure")
            right = stack.pop()
            left = stack.pop()
            stack.append(ExpressionNode(operator=token, left=left, right=right))
        else:
            # parse numbers
            if "'" in token:
                whole, frac = token.split("'")
                num, den = frac.split('/')
                value = Fraction(int(whole)) + Fraction(int(num), int(den))
            elif '/' in token:
                num, den = token.split('/')
                value = Fraction(int(num), int(den))
            else:
                value = Fraction(int(token))
            stack.append(ExpressionNode(value=value))

    if len(stack) != 1:
        raise ValueError("Invalid expression after parsing")

    return stack[0]

def main():
    parser = argparse.ArgumentParser(description="小学四则运算题目生成器")
    parser.add_argument("-n", type=int, help="生成题目的数量")
    parser.add_argument("-r", type=int, help="题目中数值的范围")
    parser.add_argument("-e", type=str, help="题目文件路径")
    parser.add_argument("-a", type=str, help="答案文件路径")
    
    args = parser.parse_args()
    
    if args.n is not None and args.r is not None:
        generate_exercises(args.n, args.r)
        print(f"已生成 {args.n} 道题目和答案")
    elif args.e is not None and args.a is not None:
        try:
            grade_path = grade_exercises(args.e, args.a)
            print("批改完成，结果已保存到:", grade_path)
            # Also print the content to stdout for immediate inspection
            try:
                with open(grade_path, 'r', encoding='utf-8') as gf:
                    print('\n--- Grade.txt 内容 ---')
                    print(gf.read())
                    print('--- 结束 ---')
            except Exception as e:
                print('无法读取 Grade.txt:', e)
        except Exception as e:
            print('批改过程中发生错误:', e)
    else:
        parser.print_help()
        sys.exit(1)

if __name__ == "__main__":
    main()
