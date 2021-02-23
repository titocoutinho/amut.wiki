openapi: 3.0.3
info:
  title: R2C3 - Bilateral - 3952
  description: API para serviços bilaterais - 3952
  termsOfService: https://associacao/bilateral-3952.html
  version: 0.0.32
servers:
  - url: https://cip/api/v1
    description: cip producao
  - url: https://cerc/api/v1
    description: cerc producao
  - url: https://tag/api/v1
    description: tag producao
x-cip:
  model-package: br.org.cip.api.r2c3.model
  api-package: br.org.cip.api.r2c3
  group-id: br.org.cip.api.r2c3
  artifact-id: api-r2c3-bilateral
  api-version: 0.0.32
paths:
  /agenda:
    post:
      x-cip:
        funcionalidade: INTP004
        requirements: CLIENT_CREDENTIALS
      tags:
        - síncrono
      summary: INTP004 , síncrono , resultado único
      description: Envio de agenda por força de contrato ou opt-in
      operationId: postAgenda
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: '#/components/parameters/phAcceptEncoding'
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/Agenda'
      responses:
        200:
          description: "OK"
          headers:
            'idControleCequisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'idControleRecepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /agenda/rejeitar/{idbatch}:
    post:
      x-cip:
        funcionalidade: INTP002
        requirements: CLIENT_CREDENTIALS
      tags:
        - callback
      summary: INTP002 , síncrono , resultado único
      description: Solicitação de reenvio de agenda por força de contrato ou opt-in
      operationId: postAgendaRejeitar
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
        - name: idbatch
          in: path
          description: Identificador da agenda
          required: true
          schema:
            type: string
            maxLength: 36
            minLength: 1
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/AgendaRejeitar'
      responses:
        200:
          description: OK
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'id-controle-resposta':
              $ref: '#/components/headers/idControleResposta'
            'id-controle-confirmacao':
              $ref: '#/components/headers/idControleConfirmacao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /agenda/online:
    post:
      x-cip:
        funcionalidade: INTP010
        requirements: CLIENT_CREDENTIALS
      tags:
        - assíncrono
      summary: INTP010 , assíncrono , resultado único
      description: Envio de agenda online
      operationId: postAgendaOnline
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/AgendaOnline'
      responses:
        202:
          description: "Accepted"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/AgendaOnlineResponse'

  /agenda/posicao:
    post:
      x-cip:
        funcionalidade: INTP005
        requirements: CLIENT_CREDENTIALS
      tags:
        - callback
      summary: INTP005 , callback , resultado único
      description: Retorno agenda online
      operationId: postAgendaPosicao
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: '#/components/parameters/idControleRecepcao'
        - $ref: '#/components/parameters/idControleResposta'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/AgendaPosicao'
      responses:
        200:
          description: "OK"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'id-controle-resposta':
              $ref: '#/components/headers/idControleResposta'
            'id-controle-confirmacao':
              $ref: '#/components/headers/idControleConfirmacao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /contrato:
    post:
      x-cip:
        funcionalidade: INTP007
        requirements: CLIENT_CREDENTIALS
      tags:
        - assíncrono
      summary: INTP007 , assíncrono , resultado único
      description: Envio de contrato
      operationId: postContrato
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/Contrato'
      responses:
        202:
          description: "Accepted"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponseContrato'
        400:
          description: Erro de validação
        500:
          description: Erro interno

    patch:
      x-cip:
        funcionalidade: INTP008
        requirements: CLIENT_CREDENTIALS
      tags:
        - callback
      summary: INTP008 , callback , resultado único
      description: Resposta contrato
      operationId: patchContrato
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: '#/components/parameters/idControleRecepcao'
        - $ref: '#/components/parameters/idControleResposta'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/ContratoPatch'
      responses:
        202:
          description: "Accepted"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'id-controle-resposta':
              $ref: '#/components/headers/idControleResposta'
            'id-controle-confirmacao':
              $ref: "#/components/headers/idControleConfirmacao"
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponseContrato'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /notificacao/anuencia:
    post:
      x-cip:
        funcionalidade: INTP011
        requirements: CLIENT_CREDENTIALS
      tags:
        - síncrono
      summary: INTP011 , síncrono , resultado único
      description: Notificação unidade recebível
      operationId: postNotificacaoAnuencia
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/OneOfOptInOptOut'
      responses:
        200:
          description: "OK"
          headers:
            'idControleRequisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'idControleResposta':
              $ref: '#/components/headers/idControleResposta'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponseNotificacao'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /notificacao/pos_contratada:
    post:
      x-cip:
        funcionalidade: INTP006
        requirements: CLIENT_CREDENTIALS
      tags:
        - síncrono
      summary: INTP006 , síncrono , resultado único
      description: Notificação pos
      operationId: postNotificacaoPosContratada
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/NotificacaoPosContratada'
      responses:
        200:
          description: "OK"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponseNotificacao'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /contestacao:
    post:
      x-cip:
        funcionalidade: INTP012
        requirements: CLIENT_CREDENTIALS
      tags:
        - síncrono
      summary: INTP012 , síncrono , resultado único
      description: Contestação
      operationId: postContestacao
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/ContestacaoInterop'
      responses:
        200:
          description: "OK"
          headers:
            'id-controle-resposta':
              $ref: '#/components/headers/idControleResposta'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ContestacaoResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /contrato/cancelamento:
    post:
      x-cip:
        funcionalidade: INTP013
        requirements: CLIENT_CREDENTIALS
        operacao: Cancelar
      tags:
        - assíncrono
      summary: INTP013 , assincrono
      description: Cancelamento
      operationId: postContratoCancelamento
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: '#/components/parameters/phAcceptEncoding'
        - $ref: '#/components/parameters/phContentEncoding'
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/Cancelamento'
      responses:
        200:
          description: "OK"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

  /contrato/cancelamento/resposta:
    post:
      x-cip:
        funcionalidade: INTP014
        requirements: CLIENT_CREDENTIALS
        operacao: RespostaCancelar
      tags:
        - callback
      summary: INTP014 , callback , resultado único
      description: Retorno cancelamento de contrato
      operationId: postContratoCancelamentoResposta
      parameters:
        - $ref: '#/components/parameters/idControleRequisicao'
        - $ref: '#/components/parameters/idControleRecepcao'
        - $ref: '#/components/parameters/idControleResposta'
        - $ref: "#/components/parameters/phAcceptEncoding"
        - $ref: "#/components/parameters/phContentEncoding"
      requestBody:
        content:
          application/json; charset=utf-8:
            schema:
              $ref: '#/components/schemas/CancelamentoResposta'
      responses:
        200:
          description: "OK"
          headers:
            'id-controle-requisicao':
              $ref: '#/components/headers/idControleRequisicao'
            'id-controle-recepcao':
              $ref: '#/components/headers/idControleRecepcao'
            'id-controle-resposta':
              $ref: '#/components/headers/idControleResposta'
            'id-controle-confirmacao':
              $ref: '#/components/headers/idControleConfirmacao'
            'Content-Encoding':
              $ref: "#/components/headers/phContentEncoding"
          content:
            application/json; charset=utf-8:
              schema:
                $ref: '#/components/schemas/GenericResponse'
        400:
          description: Erro de validação
        500:
          description: Erro interno

security:
  - oAuth2ClientCredentials: []
components:
  securitySchemes:
    oAuth2ClientCredentials:
      type: oauth2
      flows:
        clientCredentials:
          tokenUrl: /oauth2/token/
          scopes: {}
  schemas:
    OneOfOptInOptOut:
      type: object
      required:
        - idComunicacao
        - tipoComunicacao
        - idControle
        - cpfCnpjSolicitante
      properties:
        idComunicacao:
          type: string
          description: Id da comunicação
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        tipoComunicacao:
          type: string
          description: Tipo da comunicação
        idControle:
          type: string
          description: Id do controle
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        cpfCnpjUsuarioFinalRecebedorOuTitular:
          type: string
          description: Cpf ou Cnpj do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        cnpjCredenciadora:
          type: string
          description: Cpf ou Cnpj do originador
          pattern: ^\d{14}$
        arranjo:
          type: string
          description: Arranjo
          minLength: 3
          maxLength: 3
        cpfCnpjSolicitante:
          type: string
          description: Cpf ou Cnpj do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        cpfCnpjCredor:
          type: string
          description: Cpf ou Cnpj do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        dataInicio:
          type: string
          description: Data inicio
          format: date
        dataFim:
          type: string
          description: Data fim
          format: date
        tipo:
          type: string
          description: Tipo de optin

    OptIn:
      required:
        - cpfCnpjUsuarioFinalRecebedorOuTitular
        - cnpjCredenciadora
        - arranjo
        - cpfCnpjCredor
        - dataInicio
        - dataFim
        - tipo
      allOf:
        - $ref: '#/components/schemas/OneOfOptInOptOut'
        - type: object
      properties:
        cnpjCredenciadora:
          type: string
          description: Cnpj da Credenciadora
          pattern: (^\d{14}$)|(^\d{11}$)
        arranjo:
          type: string
          description: Arranjo
        cpfCnpjCredor:
          type: string
          description: Cnpj do credor

    OptOut:
      type: object
      allOf:
        - $ref: '#/components/schemas/OneOfOptInOptOut'
        - type: object

    DadosControle:
      required:
        - dataCriacao
        - dataReferencia
        - idBatch
      type: object
      properties:
        dataCriacao:
          type: string
          description: Data de criação da agenda
          format: date
        dataReferencia:
          type: string
          description: Data de corte dos dados gerados
          format: date
        idBatch:
          type: string
          description: Identificador do lote de dados
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b

    DadosControleContrato:
      required:
        - dataCriacao
        - dataReferencia
        - idEfeitoContrato
      type: object
      properties:
        dataCriacao:
          type: string
          description: Data de criação da agenda
          format: date
        dataReferencia:
          type: string
          description: Data de corte dos dados gerados
          format: date
        idEfeitoContrato:
          type: string
          description: Id do efeito do contrato
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        idEfeitoContratosRenegociados:
          type: array
          description: Lista de ids dos efeitos do contrato renegociados
          items:
            type: string
            pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b

    Cancelamento:
      required:
        - idBatch
        - dataCriacao
        - dataReferencia
        - idEfeitoContrato
      type: object
      properties:
        idBatch:
          type: string
          description: Identificador do lote de dados
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        dataCriacao:
          type: string
          description: Data de criação da agenda
          format: date
        dataReferencia:
          type: string
          description: Data de corte dos dados gerados
          format: date
        idEfeitoContrato:
          type: string
          description: Id do efeito contrato
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
    AgendaPosicao:
      required:
        - dadosControle
        - recebiveis
      type: object
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControle'
        recebiveis:
          type: array
          description: Recebiveis
          items:
            $ref: '#/components/schemas/Recebivel'
        efeitosContratos:
          type: array
          description: Lista de efeitos de contrato
          items:
            $ref: '#/components/schemas/EfeitoContrato'
    Domicilio:
      required:
        - valorLiquidacao
        - tipoConta
        - conta
        - ispb
        - tipoDocumento
        - documentoTitularConta
      type: object
      properties:
        valorLiquidacao:
          type: number
          description: Valor total da liquidação
          minimum: 0
        tipoConta:
          type: string
          description: Tipo de conta(CC, CD, CG, CI, PG ou PP)
          enum: [CC, CD, CG, CI, PG, PP]
        agencia:
          type: string
          description: Número da agência
          maxLength: 8
        conta:
          type: string
          description: Número da conta corrente
          maxLength: 20
        digitoConta:
          type: string
          description: Dígito da conta corrente
          maxLength: 2
        ispb:
          type: string
          description: Código ISPB
          maxLength: 8
        tipoDocumento:
          type: string
          description: Tipo de documento(CPF ou CNPJ)
          enum: [CNPJ, CPF]
        documentoTitularConta:
          type: string
          description: CPF(11 dígitos) ou CNPJ (14 dígitos) do Originador
          pattern: (^\d{14}$)|(^\d{11}$)
    DomicilioRecebivel:
      required:
        - tipoConta
        - conta
        - ispb
        - tipoDocumento
        - documentoTitularConta
      type: object
      properties:
        tipoConta:
          type: string
          description: Tipo de conta(CC, CD, CG, CI, PG ou PP)
          enum: [CC, CD, CG, CI, PG, PP]
        agencia:
          type: string
          description: Número da agência
          maxLength: 8
        conta:
          type: string
          description: Número da conta corrente
          maxLength: 20
        digitoConta:
          type: string
          description: Dígito da conta corrente
          maxLength: 2
        ispb:
          type: string
          description: Código ISPB
          maxLength: 8
        tipoDocumento:
          type: string
          description: Tipo de documento(CPF ou CNPJ)
          enum: [CPF, CNPJ]
        documentoTitularConta:
          type: string
          description: CPF(11 dígitos) ou CNPJ (14 dígitos) do Originador
          pattern: (^\d{14}$)|(^\d{11}$)

    RecebivelNotificacao:
      type: object
      required:
        - arranjo
        - liquidacoes
      properties:
        arranjo:
          type: string
          description: Arranjo de pagamento
          minLength: 3
          maxLength: 3
        liquidacoes:
          type: array
          description: Liquidações
          items:
            $ref: '#/components/schemas/LiquidacaoNotificacao'
    LiquidacaoNotificacao:
      type: object
      required:
        - dataLiquidacaoEfetiva
        - dataPrevistaLiquidacao
        - domicilios
      properties:
        dataLiquidacaoEfetiva:
          type: string
          description: Data efetiva da liquidação
          format: date
        dataPrevistaLiquidacao:
          type: string
          description: Data prevista da liquidação
          format: date
        domicilios:
          type: array
          description: Dados do domicílio bancário
          items:
            $ref: '#/components/schemas/Domicilio'
    Liquidacao:
      required:
        - tipoObrigacao
        - domicilio
      type: object
      properties:
        tipoObrigacao:
          type: string
          description: Tipo de obrigação(efeitoContratado, saldoLivre)
          enum: [efeitoContratado, saldoLivre]
        idEfeitoContrato:
          type: string
          description: identificador do efeito de contrato
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        indicadorOrdemEfeito:
          type: integer
          description: Identificador do efeito de contrato
          minimum: 0
          maximum: 9999
        dataEfetivaLiquidacao:
          type: string
          description: Data efetiva da liquidação
          format: date
        domicilios:
          type: array
          description: Dados do domicílio bancário
          items:
            $ref: '#/components/schemas/Domicilio'
    DataLiquidacao:
      required:
        - dataPrevistaLiquidacao
        - valorConstituidoTotal
        - liquidacoes
      type: object
      properties:
        dataPrevistaLiquidacao:
          type: string
          description: Data prevista para a liquidação
          format: date
        valorConstituidoTotal:
          type: number
          description: Valor total da UR
        valorConstituidoPreContratado:
          type: number
          description: Valor total antecipado na antecipação pré-contrada
        liquidacoes:
          type: array
          description: Liquidações
          items:
            $ref: '#/components/schemas/Liquidacao'
    RecebivelAbrangido:
      type: object
      required:
        - dataPrevistaLiquidacao
        - valorComprometido
        - domicilios
      properties:
        dataPrevistaLiquidacao:
          type: string
          description: Data de vencimento do contrato
          format: date
        valorComprometido:
          type: number
          description: Valor comprometido do contrato
        indicadorOrdemEfeito:
          type: number
          description: Valor comprometido do contrato

    Recebivel:
      required:
        - idAnuencia
        - cnpjCredenciadora
        - cpfCnpjOriginador
        - arranjo
        - datas
      type: object
      properties:
        idAnuencia:
          type: array
          description: Identificadores das anuencias
          items:
            type: string
            pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        cnpjCredenciadora:
          type: string
          description: Cnpj da credenciadora
          pattern: (^\d{14}$)
        cpfCnpjOriginador:
          type: string
          description: CPF ou CNPJ do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        arranjo:
          type: string
          description: Arranjo de pagamento
          minLength: 3
          maxLength: 3
        datas:
          type: array
          description: Informações de liquidações
          items:
            $ref: '#/components/schemas/DataLiquidacao'
    AgendaRejeitar:
      required:
        - dadosControle
        - erros
      type: object
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControle'
        erros:
          type: array
          description: Mensagens de erros
          items:
            type: string
    GrupoEfeito:
      required:
        - domicilio
        - cpfCnpjOriginador
        - cnpjCredenciadora
        - cpfCnpjTitular
        - arranjo
        - recebiveisAbrangidos
      type: object
      properties:
        domicilio:
          type: object
          description: Dados do domicílio bancário
          $ref: '#/components/schemas/DomicilioRecebivel'
        cpfCnpjOriginador:
          type: string
          description: CPF(11 dígitos) ou CNPJ(14 dígitos)
          pattern: (^\d{14}$)|(^\d{11}$)
        cnpjCredenciadora:
          type: string
          description: CNPJ da credenciadora
          pattern: (^\d{14}$)
        cpfCnpjTitular:
          type: string
          description: CPF(11 dígitos) ou CNPJ(14 dígitos)
          pattern: (^\d{14}$)|(^\d{11}$)
        arranjo:
          type: string
          description: Arranjo de pagamento
          minLength: 3
          maxLength: 3
        recebiveisAbrangidos:
          type: array
          description: Lista de arranjos de recebíveis
          items:
            $ref: '#/components/schemas/RecebivelAbrangido'
    EfeitoContrato:
      required:
        - cpfCnpjTitularContrato
        - idEfeitoContrato
        - tipoEfeito
        - dataVencimentoEfeito
        - saldoDevedorOuLimite
        - regraDivisao
        - regraReparticao
      type: object
      properties:
        cpfCnpjTitularContrato:
          type: string
          description: CPF ou CNPJ titular
          pattern: (^\d{14}$)|(^\d{11}$)
        idEfeitoContrato:
          type: string
          description: Identificador do efeito de contrato
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        tipoEfeito:
          type: string
          description: Tipo de efeito
          enum: [garantia, alteracaoTitularidade, restricao]
        tipoOnus:
          type: string
          description: Tipo de onus
          enum: [cessaoFiduciaria, penhor, penhora]
        dataVencimentoEfeito:
          type: string
          description: Data de vencimento do contrato
          format: date
        saldoDevedorOuLimite:
          type: number
          description: Saldo devedor do contrato
        valorASerMantido:
          type: number
          description: Valor a ser mantido
        regraDivisao:
          type: string
          description: Regra de divisão(porcentagem, valorFixo)
          enum: [porcentagem, valorFixo]
        porcentagem:
          type: number
          description: Porcentagem da regra de divisão do contrato
        regraReparticao:
          type: string
          description: Regra de repartição(overall,individual)
          enum: [overall, individual]

    ContestacaoInterop:
      required:
        - idContestacao
        - cnpjRecebedora
        - cpfCnpjUsuarioFinalRecebedorOuTitular
        - cpfCnpjDestino
        - motivo
        - objetoContestacao
        - descricao
      type: object
      properties:
        idContestacao:
          type: string
          description: Identificador da comunicação
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        cnpjRecebedora:
          type: string
          description: Cnpj da registradora recebedora
          pattern: ^\d{14}$
        cpfCnpjUsuarioFinalRecebedorOuTitular:
          type: string
          description: Cpf ou Cnpj
          pattern: (^\d{14}$)|(^\d{11}$)
        cpfCnpjDestino:
          type: string
          description: Identificador da comunicação
          pattern: (^\d{14}$)|(^\d{11}$)
        motivo:
          type: string
          description: Motivo da contestação
          maxLength: 80
        idAnuencia:
          type: array
          description: Identificadores das anuencias
          items:
            type: string
            pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        idEfeitoContrato:
          type: array
          description: Identificadores dos contratos
          items:
            type: string
            pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        descricao:
          type: string
          description: Identificador da comunicação
          maxLength: 4000

    ContestacaoResponse:
      type: object
      required:
        - idContestacao
        - cnpjRecebedora
        - cpfCnpj
        - cpfCnpjDestino
      properties:
        idContestacao:
          type: string
        cnpjRecebedora:
          type: string
        cpfCnpj:
          type: string
        cpfCnpjDestino:
          type: string
        erros:
          type: array
          description: Mensagens de erros
          items:
            type: string

    NotificacaoPosContratada:
      type: object
      required:
        - idComunicacao
        - cpfCnpjTitular
        - cnpjCredenciadora
        - cpfCnpjOriginador
        - arranjo
        - liquidacoes
      properties:
        idComunicacao:
          type: string
          description: Identificador da comunicação
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        cpfCnpjTitular:
          type: string
          description: CPF (11 dígitos) ou CNPJ (14 dígitos)
          pattern: (^\d{14}$)|(^\d{11}$)
        cnpjCredenciadora:
          type: string
          description: Cnpj da credenciadora
          pattern: (^\d{14}$)
        cpfCnpjOriginador:
          type: string
          description: Cpf ou Cnpj do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        recebiveis:
          type: array
          description: Recebíveis
          items:
            $ref: '#/components/schemas/RecebivelNotificacao'
    Agenda:
      required:
        - dadosControle
        - recebiveis
      type: object
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControle'
        recebiveis:
          type: array
          description: Lista de recebíveis
          items:
            $ref: '#/components/schemas/Recebivel'
        efeitosContratos:
          type: array
          description: Lista de efeitos contratos
          items:
            $ref: '#/components/schemas/EfeitoContrato'

    AgendaOnline:
      type: object
      required:
        - idBatch
        - cpfCnpjCredenciadora
        - dataInicio
        - dataFim
      properties:
        idBatch:
          type: string
          description: Identificador do lote de dados
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        cpfCnpjOriginador:
          type: string
          description: CPF (11 dígitos) ou CNPJ (14 dígitos) do originador
          pattern: (^\d{14}$)|(^\d{11}$)
        cpfCnpjTitular:
          type: string
          description: CPF (11 dígitos) ou CNPJ (14 dígitos) do titular
          pattern: (^\d{14}$)|(^\d{11}$)
        cpfCnpjCredenciadora:
          type: string
          description: CPF (11 dígitos) ou CNPJ (14 dígitos) do solicitante
          pattern: (^\d{14}$)|(^\d{11}$)
        arranjo:
          type: string
          description: Arranjo de pagamento
          minLength: 3
          maxLength: 3
        idAnuencia:
          type: array
          description: Identificadores das anuencias
          items:
            type: string
            pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        idEfeitoContrato:
          type: string
          description: Id do contrato
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        dataInicio:
          type: string
          description: Data de inicio da pesquisa
          format: date
        dataFim:
          type: string
          description: Data fim da pesquisa
          format: date

    AgendaOnlineResponse:
      type: object
      required:
        - idBatch
        - cpfCnpjCredenciadora
        - dataInicio
        - dataFim
        - erros
      properties:
        idBatch:
          type: string
        cpfCnpjOriginador:
          type: string
        cpfCnpjTitular:
          type: string
        cpfCnpjCredenciadora:
          type: string
        arranjo:
          type: string
        idAnuencia:
          type: array
          items:
            type: string
        idContrato:
          type: string
        dataInicio:
          type: string
          format: date
        dataFim:
          type: string
          format: date
        erros:
          type: array
          items:
            type: string

    ContratoPatch:
      type: object
      required:
        - dadosControle
        - idBatch
        - idEfeitoContrato
        - indicadorStatus
        - grupoEfeitos
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControleContrato'
        indicadorStatus:
          type: integer
          description: Status
          minimum: 0
          maximum: 1
        motivoRecusa:
          type: string
          description: Motivo da recusa
          maxLength: 500
        idContratoExterno:
          type: string
          description: Identificador do contrato externo
          maxLength: 40
        grupoEfeitos:
          type: array
          description: Grupos de Efeitos
          items:
            $ref: '#/components/schemas/GrupoEfeito'

    Contrato:
      type: object
      required:
        - dadosControle
        - tipoEfeito
        - tipoOperacao
        - dataVencimentoEfeito
        - dataAssinatura
        - saldoDevedorOuLimite
        - regraDivisao
        - regraReparticao
        - cpfCnpjCredor
        - grupoEfeitos
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControleContrato'
        tipoEfeito:
          type: string
          description: Tipo de efeito
          enum: [garantia, alteracaoTitularidade, restricao]
        tipoOnus:
          type: string
          description: Tipo de onus
          enum: [cessaoFiduciaria, penhor, penhora]
        tipoOperacao:
          type: string
          description: Tipo de operacao
          enum: [CRIACAO, ALTERACAO]
        dataVencimentoEfeito:
          type: string
          description: Data de vencimento do efeito de contrato
          format: date
        dataAssinatura:
          type: string
          description: Data de assinatura
          format: date
        saldoDevedorOuLimite:
          type: number
          description: Saldo devedor do  contrato
        valorASerMantido:
          type: number
          description: Limite a ser mandito em garantia
        regraDivisao:
          type: string
          description: Regra de divisão(porcentagem, valorFixo)
          enum: [porcentagem, valorFixo]
        porcentagem:
          type: number
          description: Porcentagem da regra de divisão do contrato
        regraReparticao:
          type: string
          description: Regra de repartição(overall,individual)
          enum: [overall, individual]
        cpfCnpjCredor:
          type: string
          description: CPF(11 dígitos) ou CNPJ(14 dígitos)
          pattern: (^\d{14}$)|(^\d{11}$)
        idContratoExterno:
          type: string
          description: Identificador do contrato externo
          maxLength: 40
        grupoEfeitos:
          type: array
          description: Grupos de Efeitos
          items:
            $ref: '#/components/schemas/GrupoEfeito'

    CancelamentoResposta:
      type: object
      required:
        - idBatch
        - dataCriacao
        - dataReferencia
        - idEfeitoContrato
      properties:
        idBatch:
          type: string
        dataCriacao:
          type: string
          format: date
        dataReferencia:
          type: string
          format: date
        idEfeitoContrato:
          type: string
          pattern: \b[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}\b
        erros:
          type: array
          items:
            type: string

    GenericResponse:
      type: object
      required:
        - dadosControle
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControle'
        erros:
          type: array
          items:
            type: string

    GenericResponseContrato:
      type: object
      required:
        - dadosControle
      properties:
        dadosControle:
          $ref: '#/components/schemas/DadosControleContrato'
        erros:
          type: array
          items:
            type: string

    GenericResponseNotificacao:
      type: object
      required:
        - idComunicacao
      properties:
        idComunicacao:
          type: string
        erros:
          type: array
          description: Mensagens de erros
          items:
            type: string

  headers:
    phContentEncoding:
      schema:
        description: Define a codificação de compressão da requisição. Caso deseje-se compactar utilizar o gzip.
        type: string
    idControleRequisicao:
      schema:
        description: Criado e informado na requisição pela signataria requisitante
        type: string
    idControleRecepcao:
      schema:
        description: Criado e informado no response pela signatária
        type: string
    idControleResposta:
      schema:
        description: Criado e informado no response pela signatária. Informação deve estar presente na transação de callback
        type: string
    idControleConfirmacao:
      schema:
        description: Define a codificação de compressão da requisição. Caso deseje-se compactar utilizar o gzip.
        type: string

  parameters:
    phAcceptEncoding:
      name: Accept-Encoding
      in: header
      description: Define as codificações possíveis para a resposta. Caso deseje-se que a resposta seja compactada preencher com gzip.
      schema:
        type: string
        default: gzip
    phContentEncoding:
      name: Content-Encoding
      in: header
      description: Define a codificação de compressão da requisição. Caso deseje-se compactar utilizar o gzip.
      schema:
        type: string
    idControleRequisicao:
      name: idControleRequisicao
      in: header
      description: Criado e informado na requisição pela signataria requisitante
      required: true
      schema:
        type: string
    idControleRecepcao:
      name: idControleRecepcao
      in: header
      description: Criado e informado no response pela signatária
      required: true
      schema:
        type: string
    idControleResposta:
      name: idControleResposta
      in: header
      description: Criado e informado no response pela signatária. Informação deve estar presente na transação de callback
      required: true
      schema:
        type: string
    idControleConfirmacao:
      name: idControleConfirmacao
      in: header
      description: Id do controle de confirmação.
      required: true
      schema:
        type: string
