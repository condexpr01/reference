# Java SE8 in EBNF
```ebnf
<CompilationUnit> ::= [<PackageDeclaration>] {<ImportDeclaration>} {<TypeDeclaration>}

(* <Type> ::= <PrimitiveType> '|' <ReferenceType> *)
(* <PackageName> ::= <Identifier> | <PackageName> '.' <Identifier> *)

(***************************************)
<PackageDeclaration> ::= {<PackageModifier>} "package" <Identifier> {'.' <Identifier>} ';'

<ImportDeclaration> ::=
	  <SingleTypeImportDeclaration>
	| <TypeImportOnDemandDeclaration>
	| <SingleStaticImportDeclaration>
	| <StaticImportOnDemandDeclaration>

<TypeDeclaration> ::=
	  <ClassDeclaration>
	| <InterfaceDeclaration>
	| ';'

(***************************************)
<PackageModifier> ::= <Annotation>

<Identifier> ::= <IdentifierChars>

<SingleTypeImportDeclaration>::= "import" <TypeName> ';'
<TypeImportOnDemandDeclaration>::= "import" <PackageOrTypeName> '.' '*' ';'
<SingleStaticImportDeclaration>::= "import" "static" <TypeName> '.' <Identifier> ';'
<StaticImportOnDemandDeclaration>::= "import" "static" <TypeName> '.' '*' ';'

<ClassDeclaration> ::= <NormalClassDeclaration> | <EnumDeclaration>
<InterfaceDeclaration> ::= <NormalInterfaceDeclaration> | <AnnotationTypeDeclaration>

(***************************************)
<Annotation> ::= <NormalAnnotation> | <MarkerAnnotation> | <SingleElementAnnotation>

<IdentifierChars> ::= <JavaLetter> {<JavaLetterOrDigit>}

<TypeName> ::= <Identifier> | <PackageOrTypeName> '.' <Identifier>

<PackageOrTypeName> ::=
	  <Identifier>
	| <PackageOrTypeName> '.' <Identifier>

<NormalClassDeclaration> ::=
{<ClassModifier>} "class" <Identifier> [<TypeParameters>] [<Superclass>] [<Superinterfaces>] <ClassBody>

<EnumDeclaration> ::= {<ClassModifier>} "enum" <Identifier> [<Superinterfaces>] <EnumBody>

<NormalInterfaceDeclaration> ::=
{<InterfaceModifier>} "interface" <Identifier> [<TypeParameters>] [<ExtendsInterfaces>] <InterfaceBody>

<AnnotationTypeDeclaration> ::= {<InterfaceModifier>} '@' "interface" <Identifier> <AnnotationTypeBody>

(***************************************)
<NormalAnnotation> ::= '@' <TypeName> '(' [<ElementValuePairList>] ')'
<MarkerAnnotation> ::= '@' <TypeName>
<SingleElementAnnotation> ::= '@' <TypeName> ( <ElementValue> )

<JavaLetter> ::= ? any Unicode character that is a "Java letter" ?
<JavaLetterOrDigit> ::= ? any Unicode character that is a "Java letter-or-digit" ?

<ClassModifier> ::=
	  <Annotation>
	| 'public' | 'protected' | 'private'
	| 'abstract' | 'static' | 'final'
	| 'strictfp'

<TypeParameters> ::= '<' <TypeParameterList> '>'

<Superclass> ::= 'extends' <ClassType>
<Superinterfaces> ::= 'implements' <InterfaceTypeList>

<ClassBody> ::= '{' {<ClassBodyDeclaration>} '}'

<EnumBody> ::= '{' [<EnumConstantList>] [','] [<EnumBodyDeclarations>] '}'

<InterfaceModifier> ::=
	  <Annotation>
	| 'public' | 'protected' | 'private'
	| 'abstract' | 'static'
	| 'strictfp'

<ExtendsInterfaces> ::= 'extends' <InterfaceTypeList>

<InterfaceBody> ::= '{' {<InterfaceMemberDeclaration>} '}'

<AnnotationTypeBody> ::= '{' {<AnnotationTypeMemberDeclaration>} '}'

(***************************************)
<ElementValuePairList> ::= <ElementValuePair> {',' <ElementValuePair>}

<ElementValue> ::=
	  <ConditionalExpression>
	| <ElementValueArrayInitializer>
	| <Annotation>

<TypeParameterList> ::= <TypeParameter> {',' <TypeParameter>}

<ClassType> ::=
	 {<Annotation>} <Identifier> [<TypeArguments>]
	| <ClassOrInterfaceType> '.' {<Annotation>} <Identifier> [<TypeArguments>]

<InterfaceTypeList> ::= <InterfaceType> { ',' <InterfaceType>}

<ClassBodyDeclaration> ::=
	  <ClassMemberDeclaration>
	| <InstanceInitializer>
	| <StaticInitializer>
	| <ConstructorDeclaration>

<EnumConstantList> ::= <EnumConstant> {',' <EnumConstant>}

<EnumBodyDeclarations> ::= ';' {<ClassBodyDeclaration>}

<InterfaceMemberDeclaration> ::=
	  <ConstantDeclaration>
	| <InterfaceMethodDeclaration>
	| <ClassDeclaration>
	| <InterfaceDeclaration>
	| ';'

<AnnotationTypeMemberDeclaration> ::=
	  <AnnotationTypeElementDeclaration>
	| <ConstantDeclaration>
	| <ClassDeclaration>
	| <InterfaceDeclaration>
	| ';'

(***************************************)
<ElementValuePair> ::= <Identifier> '=' <ElementValue>

<ConditionalExpression> ::=
	  <ConditionalOrExpression>
	| <ConditionalOrExpression> '?' <Expression> ':' <ConditionalExpression>
	| <ConditionalOrExpression> '?' <Expression> ':' <LambdaExpression>

<ElementValueArrayInitializer> ::= '{' [<ElementValueList>] [','] '}'

<TypeParameter> ::= {<TypeParameterModifier>} <Identifier> [<TypeBound>]
<TypeArguments> ::= '<' <TypeArgumentList> '>'

<ClassOrInterfaceType> ::= <ClassType> | <InterfaceType>

<InterfaceType> ::= <ClassType>

<ClassMemberDeclaration> ::=
	  <FieldDeclaration>
	| <MethodDeclaration>
	| <ClassDeclaration>
	| <InterfaceDeclaration>
	| ';'

<InstanceInitializer> ::= <Block>
<StaticInitializer> ::= 'static' <Block>
<ConstructorDeclaration> ::= {<ConstructorModifier>} <ConstructorDeclarator> [<Throws>] <ConstructorBody>

<EnumConstant> ::= {<EnumConstantModifier>} <Identifier> [( [<ArgumentList>] )] [<ClassBody>]

<ConstantDeclaration> ::= {<ConstantModifier>} <UnannType> <VariableDeclaratorList> ';'

<InterfaceMethodDeclaration> ::= {<InterfaceMethodModifier>} <MethodHeader> <MethodBody>

<AnnotationTypeElementDeclaration> ::=
	{<AnnotationTypeElementModifier>} <UnannType> <Identifier> '(' ')' [<Dims>] [<DefaultValue>] ';'

(***************************************)
<ConditionalOrExpression> ::=
	  <ConditionalAndExpression>
	| <ConditionalOrExpression> '||' <ConditionalAndExpression>

<Expression>> ::= <LambdaExpression> | <AssignmentExpression>

<LambdaExpression> ::= <LambdaParameters> "->" <LambdaBody>

<ElementValueList> ::= <ElementValue> {',' <ElementValue>}

<TypeParameterModifier> ::= <Annotation>

<TypeBound> ::=
	  "extends" <TypeVariable>
	| "extends" <ClassOrInterfaceType> {<AdditionalBound>}

<TypeArgumentList> ::= <TypeArgument> {',' <TypeArgument>}

<FieldDeclaration> ::= {<FieldModifier>} <UnannType> <VariableDeclaratorList> ';'

<MethodDeclaration> ::= {<MethodModifier>} <MethodHeader> <MethodBody>

<Block> ::= '{' [<BlockStatements>] '}'

<ConstructorModifier> ::= <Annotation> | "public" | "protected" | "private"

<ConstructorDeclarator> ::= [<TypeParameters>] <SimpleTypeName> '(' [<FormalParameterList>] ')'

<Throws> ::= "throws" <ExceptionTypeList>

<ConstructorBody> ::= '{' [<ExplicitConstructorInvocation>] [<BlockStatements>] '}'

<EnumConstantModifier> ::= <Annotation>

<ArgumentList> ::= <Expression> {',' <Expression>}

<ConstantModifier> ::= <Annotation> | "public" | "static" | "final"

<UnannType> ::=
	  <UnannPrimitiveType>
	| <UnannReferenceType>

<VariableDeclaratorList> ::= <VariableDeclarator> {',' <VariableDeclarator>}

<InterfaceMethodModifier> ::= <Annotation> | "public" | "abstract" | "default" | "static" | "strictfp"

<MethodHeader> ::=
	  <Result> <MethodDeclarator> [<Throws>]
	| <TypeParameters> {<Annotation>} <Result> <MethodDeclarator> [<Throws>]

<MethodBody> ::= <Block> | ';'

<AnnotationTypeElementModifier> ::= <Annotation> | "public" | "abstract"

<Dims> ::= {<Annotation>} '[' ']' {{<Annotation>} '[' ']'}

<DefaultValue> ::= "default" <ElementValue>

(***************************************)
<ConditionalAndExpression> ::=
	  <InclusiveOrExpression>
	| <ConditionalAndExpression> '&&' <InclusiveOrExpression>

<AssignmentExpression> ::=
	  <ConditionalExpression>
	| <Assignment>

<LambdaParameters> ::=
	  <Identifier>
	| '(' [<FormalParameterList>] ')'
	| '(' <InferredFormalParameterList> ')'

<LambdaBody> ::=
	  <Expression>
	| <Block>

<TypeVariable> ::= {<Annotation>} <Identifier>

<AdditionalBound> ::= '&' <InterfaceType>

<TypeArgument> ::= <ReferenceType> | <Wildcard>

<FieldModifier> ::=
	<Annotation> | "public" | "protected" | "private"
	 | "static" | "final" | "transient" | "volatile"

<MethodModifier> ::=
	  <Annotation> | "public" | "protected" | "private"
	| "abstract" | "static" | "final" 
	| "synchronized" | "native" | "strictfp"

<BlockStatements> ::= <BlockStatement> {<BlockStatement>}

<SimpleTypeName> ::= <Identifier>

<FormalParameterList> ::=
	  <ReceiverParameter>
	| <FormalParameters> ',' <LastFormalParameter>
	| <LastFormalParameter>

<ExceptionTypeList> ::= <ExceptionType> {',' <ExceptionType>}

<ExplicitConstructorInvocation> ::=
	  [<TypeArguments>] "this" '(' [<ArgumentList>] ')' ';'
	| [<TypeArguments>] "super" '(' [<ArgumentList>] ')' ';'
	| <ExpressionName> '.' [<TypeArguments>] "super" '(' [<ArgumentList>] ')' ';'
	| <Primary> '.' [<TypeArguments>] "super" '(' [<ArgumentList>] ')' ';'

<UnannPrimitiveType> ::= <NumericType> | "boolean"

<UnannReferenceType> ::=
	  <UnannClassOrInterfaceType>
	| <UnannTypeVariable>
	| <UnannArrayType>

<VariableDeclarator> ::= <VariableDeclaratorId> ['=' <VariableInitializer>]

<Result> ::= <UnannType> | "void"

<MethodDeclarator> ::= <Identifier> '(' [<FormalParameterList>] ')' [<Dims>]

(***************************************)
<InclusiveOrExpression> ::=
	  <ExclusiveOrExpression>
	| <InclusiveOrExpression> '|' <ExclusiveOrExpression>

<Assignment> ::= <LeftHandSide> <AssignmentOperator> <Expression>

<InferredFormalParameterList> ::= <Identifier> {',' <Identifier>}

<ReferenceType> ::= <ClassOrInterfaceType> | <TypeVariable> | <ArrayType>

<Wildcard> ::= {<Annotation>} '?' [<WildcardBounds>]

<BlockStatement> ::=
	  <LocalVariableDeclarationStatement>
	| <ClassDeclaration>
	| <Statement>

<ReceiverParameter> ::= {<Annotation>} <UnannType> [<Identifier> '.'] "this"

<FormalParameters> ::=
	  <FormalParameter> {',' <FormalParameter>}
	| <ReceiverParameter> {',' <FormalParameter>}

<LastFormalParameter> ::=
	  {<VariableModifier>} <UnannType> {<Annotation>} "..." <VariableDeclaratorId>
	| <FormalParameter>

<ExceptionType> ::= <ClassType> | <TypeVariable>

<ExpressionName> ::=
	  <Identifier>
	| <AmbiguousName> '.' <Identifier>

<Primary> ::= <PrimaryNoNewArray> | <ArrayCreationExpression>

<NumericType> ::= <IntegralType> | <FloatingPointType>

<UnannClassOrInterfaceType> ::= <UnannClassType> | <UnannInterfaceType>

<UnannTypeVariable> ::= <Identifier>

<UnannArrayType> ::=
	  <UnannPrimitiveType> <Dims>
	| <UnannClassOrInterfaceType> <Dims>
	| <UnannTypeVariable> <Dims>

<VariableDeclaratorId> ::= <Identifier> [<Dims>]

<VariableInitializer> ::= <Expression> | <ArrayInitializer>

(***************************************)
<ExclusiveOrExpression> ::= <AndExpression> | <ExclusiveOrExpression> '^' <AndExpression>

<LeftHandSide> ::=
	  <ExpressionName>
	| <FieldAccess>
	| <ArrayAccess>

<AssignmentOperator> ::= "=" | "*=" |  "/=" |  "%=" | "+=" | "-=" | "<<=" | ">>=" | ">>>=" | "&=" | "^=" | "|="

<ArrayType> ::=
	  <PrimitiveType> <Dims>
	| <ClassOrInterfaceType> <Dims>
	| <TypeVariable> <Dims>

<WildcardBounds> ::=
	  "extends" <ReferenceType>
	| "super" <ReferenceType>

<LocalVariableDeclarationStatement> ::= <LocalVariableDeclaration> ';'

<Statement> ::=
	  <StatementWithoutTrailingSubstatement>
	| <LabeledStatement>
	| <IfThenStatement>
	| <IfThenElseStatement>
	| <WhileStatement>
	| <ForStatement>

<FormalParameter> ::= {<VariableModifier>} <UnannType> <VariableDeclaratorId>

<VariableModifier> ::= <Annotation> "final"

<AmbiguousName> ::=
	  <Identifier>
	| <AmbiguousName> '.' <Identifier>

<PrimaryNoNewArray> ::=
  <Literal>
| <ClassLiteral>
| "this"
| <TypeName> '.' "this"
| '(' <Expression> ')'
| <ClassInstanceCreationExpression>
| <FieldAccess>
| <ArrayAccess>
| <MethodInvocation>
| <MethodReference>

<ArrayCreationExpression> ::=
  "new" <PrimitiveType> <DimExprs> [<Dims>]
| "new" <ClassOrInterfaceType> <DimExprs> [<Dims>]
| "new" <PrimitiveType> <Dims> <ArrayInitializer>
| "new" <ClassOrInterfaceType> <Dims> <ArrayInitializer>

<IntegralType> ::= "byte" | "short" | "int" | "long" | "char"
<FloatingPointType> ::= "float" | "double"

<UnannClassType> ::=
	  <Identifier> [<TypeArguments>]
	| <UnannClassOrInterfaceType> '.' {<Annotation>} <Identifier> [<TypeArguments>]

<UnannInterfaceType> ::= <UnannClassType>

<ArrayInitializer> ::= { [<VariableInitializerList>] [','] }

(***************************************)
<AndExpression> ::= <EqualityExpression> | <AndExpression> '&' <EqualityExpression>

<FieldAccess> ::=
	  <Primary> '.' <Identifier>
	| "super" '.' <Identifier>
	| <TypeName> '.' "super" '.' <Identifier>

<ArrayAccess> ::=
	  <ExpressionName> '[' <Expression> ']'
	| <PrimaryNoNewArray> '[' <Expression> ']'

<PrimitiveType> ::= {<Annotation>} <NumericType> | {<Annotation>} "boolean"

<LocalVariableDeclaration> ::= {<VariableModifier>} <UnannType> <VariableDeclaratorList>

<StatementWithoutTrailingSubstatement> ::=
	  <Block>
	| <EmptyStatement>
	| <ExpressionStatement>
	| <AssertStatement>
	| <SwitchStatement>
	| <DoStatement>
	| <BreakStatement>
	| <ContinueStatement>
	| <ReturnStatement>
	| <SynchronizedStatement>
	| <ThrowStatement>
	| <TryStatement>

<LabeledStatement> ::= <Identifier> ':' <Statement>

<IfThenStatement> ::= "if" '(' <Expression> ')' <Statement>

<IfThenElseStatement> ::= "if" '(' <Expression> ')' <StatementNoShortIf> "else" <Statement>

<WhileStatement> ::= "while" '(' <Expression> ')' <Statement>

<ForStatement> ::=
	  <BasicForStatement>
	| <EnhancedForStatement>

<Literal>::=
	  <IntegerLiteral>
	| <FloatingPointLiteral>
	| <BooleanLiteral>
	| <CharacterLiteral>
	| <StringLiteral>
	| <NullLiteral>

<ClassLiteral> ::=
	  <TypeName> { '[' ']' } '.' "class"
	| <NumericType> {'[' ']'} '.' "class"
	| "boolean" {'[' ']'} '.' "class"
	| "void" '.' "class"

<ClassInstanceCreationExpression> ::=
	  <UnqualifiedClassInstanceCreationExpression>
	| <ExpressionName> '.' <UnqualifiedClassInstanceCreationExpression>
	| <Primary> '.' <UnqualifiedClassInstanceCreationExpression>

<MethodInvocation> ::=
	  <MethodName> '(' [<ArgumentList>] ')'
	| <TypeName> '.' [<TypeArguments>] <Identifier> '(' [<ArgumentList>] ')'
	| <ExpressionName> '.' [<TypeArguments>] <Identifier> '(' [<ArgumentList>] ')'
	| <Primary> '.' [<TypeArguments>] <Identifier> '(' [<ArgumentList>] ')'
	| 'super' '.' [<TypeArguments>] <Identifier> '(' [<ArgumentList>] ')'
	| <TypeName> '.' 'super' '.' [<TypeArguments>] <Identifier> '(' [<ArgumentList>] ')'

<MethodReference> ::=
	  <ExpressionName> '::' [<TypeArguments>] <Identifier>
	| <ReferenceType> '::' [<TypeArguments>] <Identifier>
	| <Primary> '::' [<TypeArguments>] <Identifier>
	| "super" '::' [<TypeArguments>] <Identifier>
	| <TypeName> '.' "super" '::' [<TypeArguments>] <Identifier>
	| <ClassType> '::' [<TypeArguments>] "new"
	| <ArrayType> '::' "new"

<DimExprs> ::= <DimExpr> {<DimExpr>}

<VariableInitializerList> ::= <VariableInitializer> {',' <VariableInitializer>}

(***************************************)
<EqualityExpression> ::=
	  <RelationalExpression>
	| <EqualityExpression> "==" <RelationalExpression>
	| <EqualityExpression> "!=" <RelationalExpression>

<EmptyStatement> :: ';'
<ExpressionStatement> ::= <StatementExpression> ';'
<AssertStatement> ::=
	  "assert" <Expression> ';'
	| "assert" <Expression> ':' <Expression> ';'
<SwitchStatement> ::= "switch" '(' <Expression> ')' <SwitchBlock>
<DoStatement> := "do" <Statement> "while" '(' <Expression> ')' ';'
<BreakStatement> ::= "break" [<Identifier>] ';'
<ContinueStatement> ::= "continue" [<Identifier>] ';'
<ReturnStatement> ::= "return" [<Expression>] ';'
<SynchronizedStatement> ::= "synchronized" '(' <Expression> ')' <Block>
<ThrowStatement> ::= "throw" <Expression> ';'
<TryStatement> ::=
	  "try" <Block> <Catches>
	| "try" <Block> [<Catches>] <Finally>
	| <TryWithResourcesStatement>

<StatementNoShortIf> ::=
	  <StatementWithoutTrailingSubstatement>
	| <LabeledStatementNoShortIf>
	| <IfThenElseStatementNoShortIf>
	| <WhileStatementNoShortIf>
	| <ForStatementNoShortIf>

<BasicForStatement> ::= "for" '(' [<ForInit>] ';' [<Expression>] ';' [<ForUpdate>] ')' <Statement>
<EnhancedForStatement> ::= "for" '(' {<VariableModifier>} <UnannType> <VariableDeclaratorId> ':' <Expression> ')' <Statement>

<IntegerLiteral> ::= ? literal ?
<FloatingPointLiteral> ::= ? literal ?
<BooleanLiteral> ::= ? literal ?
<CharacterLiteral> ::= ? literal ?
<StringLiteral> ::= ? literal ?
<NullLiteral> ::= ? literal ?

<UnqualifiedClassInstanceCreationExpression> ::=
	"new" [<TypeArguments>] <ClassOrInterfaceTypeToInstantiate> '(' [<ArgumentList>] ')' [<ClassBody>]

<MethodName> ::= <Identifier>

<DimExpr> ::= {<Annotation>} '[' <Expression> ']'

(***************************************)
<RelationalExpression> ::=
	  <ShiftExpression>
	| <RelationalExpression> '<' ShiftExpression
	| <RelationalExpression> '>' <ShiftExpression>
	| <RelationalExpression> "<=" <ShiftExpression>
	| <RelationalExpression> ">=" <ShiftExpression>
	| <RelationalExpression> "instanceof" <ReferenceType>

<StatementExpression> ::=
	  <Assignment>
	| <PreIncrementExpression>
	| <PreDecrementExpression>
	| <PostIncrementExpression>
	| <PostDecrementExpression>
	| <MethodInvocation>
	| <ClassInstanceCreationExpression>

<SwitchBlock> ::= '{' {<SwitchBlockStatementGroup>} {<SwitchLabel>} '}'

<Catches> ::= <CatchClause> {<CatchClause>}

<Finally> ::= "finally" <Block>

<TryWithResourcesStatement> ::= "try" <ResourceSpecification> <Block> [<Catches>] [<Finally>]

<LabeledStatementNoShortIf> ::= <Identifier> ':' <StatementNoShortIf>

<IfThenElseStatementNoShortIf> ::= "if" '(' <Expression> ')' <StatementNoShortIf> "else" <StatementNoShortIf>

<WhileStatementNoShortIf> ::= "while" '(' <Expression> ')' <StatementNoShortIf>

<ForStatementNoShortIf> ::=
	  <BasicForStatementNoShortIf>
	| <EnhancedForStatementNoShortIf>

<ForInit> ::=
	  <StatementExpressionList>
	| <LocalVariableDeclaration>

<ForUpdate> ::= <StatementExpressionList>

<ClassOrInterfaceTypeToInstantiate> ::=
	{<Annotation>} <Identifier> {'.' {<Annotation>} <Identifier>} [<TypeArgumentsOrDiamond>]

(***************************************)
<ShiftExpression> ::=
	  <AdditiveExpression>
	| <ShiftExpression> "<<" <AdditiveExpression>
	| <ShiftExpression> ">>" <AdditiveExpression>
	| <ShiftExpression> ">>>" <AdditiveExpression>

<PreIncrementExpression> ::= "++" <UnaryExpression>
<PreDecrementExpression> ::= "--" <UnaryExpression>
<PostIncrementExpression> ::= <PostfixExpression> "++"
<PostDecrementExpression> ::= <PostfixExpression> "--"

<SwitchBlockStatementGroup> ::= <SwitchLabels> <BlockStatements>

<SwitchLabel> ::=
	  "case" <ConstantExpression> ':'
	| "case" <EnumConstantName> ':'
	| "default" ':'

<CatchClause> ::= "catch" '(' <CatchFormalParameter> ')' <Block>

<ResourceSpecification> ::= '(' <ResourceList> [';'] ')'

<BasicForStatementNoShortIf> ::= "for" '(' [<ForInit>] ';' [<Expression>] ';' [<ForUpdate>] ')' <StatementNoShortIf>
<EnhancedForStatementNoShortIf> ::= "for" '(' {<VariableModifier>} <UnannType> <VariableDeclaratorId> ':' <Expression> ')' <StatementNoShortIf>

<StatementExpressionList> ::= <StatementExpression> {',' <StatementExpression>}

<TypeArgumentsOrDiamond> ::= <TypeArguments> | "<>"

(***************************************)
<AdditiveExpression> ::=
	  <MultiplicativeExpression>
	| <AdditiveExpression> '+' <MultiplicativeExpression>
	| <AdditiveExpression> '-' <MultiplicativeExpression>

<UnaryExpression> ::=
	  <PreIncrementExpression>
	| <PreDecrementExpression>
	| '+' <UnaryExpression>
	| '-' <UnaryExpression>
	| <UnaryExpressionNotPlusMinus>

<SwitchLabels> ::= <SwitchLabel> {<SwitchLabel>}

<ConstantExpression> ::= <Expression>
<EnumConstantName> ::= <Identifier>

<CatchFormalParameter> ::= {<VariableModifier>} <CatchType> <VariableDeclaratorId>

<ResourceList> ::= <Resource> {';' <Resource>}

(***************************************)
<UnaryExpressionNotPlusMinus> ::=
	  <PostfixExpression>
	| '~' <UnaryExpression>
	| '!' <UnaryExpression>
	| <CastExpression>

<MultiplicativeExpression> ::=
	  <UnaryExpression>
	| <MultiplicativeExpression> '*' <UnaryExpression>
	| <MultiplicativeExpression> '/' <UnaryExpression>
	| <MultiplicativeExpression> '%' <UnaryExpression>

<CatchType> ::= <UnannClassType> {'|' <ClassType>}

<Resource> ::= {<VariableModifier>} <UnannType> <VariableDeclaratorId> '=' <Expression>

(***************************************)
<PostfixExpression> ::=
	  <Primary>
	| <ExpressionName>
	| <PostIncrementExpression>
	| <PostDecrementExpression>

<CastExpression> ::=
	  '(' <PrimitiveType> ')' <UnaryExpression>
	| '(' <ReferenceType> {<AdditionalBound>} ')' <UnaryExpressionNotPlusMinus>
	| '(' <ReferenceType> {<AdditionalBound>} ')' <LambdaExpression>
```

# Android

* structure

```shell
├── AndroidManifest.xml
├── makefile
├── res
│   └── layout
│       └── activity_main.xml
└── src
    └── com
        └── example
            └── app
                └── MainActivity.java
```

* build

```make
.PHONY: all sign

ANDROID_HOME:=$(HOME)/Android/Sdk
android_jar=$(ANDROID_HOME)/platforms/android-36/android.jar
android_tools=$(ANDROID_HOME)/build-tools/36.0.0

JAVA_HOME:=/usr/lib/jvm/java-21-openjdk

res_dir:=res
java_dir:=src

JAVA_SRCS=$$(find $(java_dir) -regex '.*\.java$$')

build_res=build/res
build_dex=build/dex
build_cls=build/cls
build_R=build/R

JAVA_CLASS=$$(find $(build_cls) -regex '.*\.class$$')
JAVA_R=$$(find $(build_R) -regex '.*\.java$$')
FLATS=$$(find $(build_res) -regex '.*\.flat$$')
DEXS=$$(find $(build_dex) -regex '.*\.dex$$')

appzip=app.zip
appname=app.apk
keystore=$(HOME)/.keystore/condexpr01.keystore

all:
	mkdir -p $(build_res)
	mkdir -p $(build_dex)
	mkdir -p $(build_cls)
	mkdir -p $(build_R)
	:
	# .xml->.flat->.zip
	$(android_tools)/aapt2 compile --dir $(res_dir) -o $(build_res)
	$(android_tools)/aapt2 link $(FLATS) -o $(build_res)/$(appzip) --java $(build_R) -I $(android_jar) --manifest AndroidManifest.xml
	:
	# .java->.class->.dex
	listargs $(JAVA_SRCS) $(JAVA_R)
	$(JAVA_HOME)/bin/javac $(JAVA_SRCS) $(JAVA_R) -d $(build_cls) -cp $(android_jar) --release 21
	$(android_tools)/d8 $(JAVA_CLASS) --output $(build_dex) --lib $(android_jar) --release
	:
	# append .dex to .apk -> .apk
	zip -uj0 $(build_res)/$(appzip) $(DEXS)
	:
	# align
	$(android_tools)/zipalign -f 4 $(build_res)/$(appzip) $(build_res)/$(appname)

sign:
	# keytool -genkeypair -keystore condexpr01.keystore -alias condexpr01key -keyalg RSA -keysize 2048 -validity 2912000
	$(android_tools)/apksigner sign --ks $(keystore) $(build_res)/$(appname)

clean:
	rm -rf build
```
