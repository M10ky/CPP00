# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    Makefile                                           :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: miokrako <miokrako@student.42antananari    +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2026/02/12 08:30:26 by miokrako          #+#    #+#              #
#    Updated: 2026/02/12 08:36:54 by miokrako         ###   ########.fr        #
#                                                                              #
# **************************************************************************** #

NAME =	megaphone

SRC = 	megaphone.cpp
OBJS =	${SRC:.cpp=.o}

CXX =	c++
CXXFLAGS =	-Wall -Wextra -Werror -std=c++98

all:	${NAME}

${NAME}:	${OBJS}
			${CXX} ${CXXFLAGS} ${OBJS} -o $@

clean:
		rm -f ${OBJS}

fclean:	clean
		rm -f ${NAME}

re:	fclean all

.PHONY:	all clean fclean re
