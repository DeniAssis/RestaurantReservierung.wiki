# python code to find a place for the guests in the 3 hotel's restaurants. 
# only one of the restaurants allows dogs to come in but there is no blick to the mountains and
# usually guests want the montains blick and take their dogs. But it is not possible, if they
# take their dogs they cannot stay in the restaurant with fenster and mountains blick.

for g in range(len(gast)):
    for r in range(len(rest)):
         if rest.loc[r, 'Zimmerrest'] == 0 :
            if reserve_machen(1,r,g) :
               rest.loc[r, 'Zimmerrest'] = gast.loc[g, 'Zimmernummer']
               break
            elif gast.loc[g, 'Hund'] == 'J' and reserve_machen(2,r,g) :
                 rest.loc[r, 'Zimmerrest'] = gast.loc[g, 'Zimmernummer']
                 break
            elif gast.loc[g, 'Hund'] == 'N' and reserve_machen(3,r,g):
                 rest.loc[r, 'Zimmerrest'] = gast.loc[g, 'Zimmernummer']
                 break
            else:
                 continue
         else:
            continue
        
example = rest
writer = pd.ExcelWriter('example.xlsx', engine='xlsxwriter')
example.to_excel(writer, 'Sheet1')
writer.save()

