```

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <assert.h>

#define BADARGS -1

int numfields(char* line, const char delim) {
	unsigned int nfields = 0;
	unsigned int offset = 0;

	for( ; offset < strlen(line); offset++)
		if(line[offset] == 124)
			nfields++;

	return nfields;
}

void tokenize(char* line, const char delim, int nfields, char** tokens) {
	int i, tkn = 1;
	int len = strlen(line);
	tokens[0] = line;

	for(i=0; i<len; i++) {
		if(line[i] == 124) {
			line[i] = '\0';
			tokens[tkn] = line+i+1;
			tkn++;
			if(tkn == nfields) {
				line[len-2] = '\0';
				break;
			} 
		}
	}
}

int main(int argc, char **argv) {
	if(argc != 2) {
		printf("Incorrect usage! test <data.tbl>\n %d %s", argc, argv[0]);
		exit(BADARGS);
	}

	FILE* f = fopen(argv[1], "r");
	if(!f) {
		perror("Error while opening file!");
		exit(EXIT_FAILURE);
	}

	char *line = NULL;
	size_t len = 0;
	ssize_t read;

	read = getline(&line, &len, f);
	unsigned int nfields = numfields(line, '|');
	char** tokens = malloc(nfields*sizeof(char *));

	double sum = 0;
	double eprice, discount, quantity;

	while(read != -1) {
		tokenize(line, '|', nfields, tokens);
		
		sscanf(tokens[4], "%lf", &quantity);
		sscanf(tokens[5], "%lf", &eprice);
		sscanf(tokens[6], "%lf", &discount);

		if(discount > 0.05 && discount < 0.07 && quantity < 24)
			sum += eprice * discount;


		read = getline(&line, &len, f);
	}

	free(line);
	free(tokens);

	printf("%lf\n", sum);
	return 0;	
}


```